# Migrate iRedMail Enterprise Edition to a new server (OpenLDAP backend)

[TOC]

!!! warning

    This is still a DRAFT document, it may miss some other important changes.

!!! attention

    This tutorial is for the OpenLDAP backend. For other backends, see [MariaDB](./ee.to.ee.mariadb.html) and [PostgreSQL](./ee.to.ee.pgsql.html).

## Summary

1. A week or a few days before migration, we recommend adding the NEW server as
   a backup MX in DNS.
2. Upgrade EE to the latest version on the OLD server.
3. Install the latest EE release on a clean NEW server with the same components,
   same first mail domain and same LDAP suffix.
4. Export SQL databases and LDAP data on the OLD server and copy exported files
   to the NEW server.
5. Import SQL databases on the NEW server.
6. Copy mailboxes, application data, custom settings, SSL certificate, EE
   settings database and LDAP bind credentials from OLD to NEW.
7. Restore LDAP data on the NEW server.
8. Stop `nginx`, `postfix` and `dovecot` on the OLD server, then sync mailboxes
   again to the NEW server.
9. Start EE and re-perform full deployment on the NEW server.
10. Verify the NEW server and update license and DNS records if needed.

## Requirements

- This migration procedure is for the OpenLDAP backend. For other backends, see [MariaDB](./ee.to.ee.mariadb.html) and [PostgreSQL](./ee.to.ee.pgsql.html).
- Both OLD and NEW servers run the same latest EE release.
- Both servers use OpenLDAP as backend database with the same LDAP suffix.
- Root access on both servers.
- `rsync` is installed on both servers.
    - Commands below use `rsync` over SSH to copy files from the OLD server to
      the NEW server as the `root` user.
    - Key-based authentication is recommended.
    - The commands use SSH port `22`; replace the user and port with your actual
      values if different.

## Before migration

- We recommend practicing the migration on a test server (e.g. a virtual machine)
  until you are familiar with the procedure and details before performing the
  real migration.
- Always back up the OLD server before starting.
- Perform the migration during a maintenance window. Stop `iredmail` before
  copying EE settings, and stop `nginx`, `postfix` and `dovecot` on the OLD
  server before the final mailbox sync.

We recommend adding the NEW server to DNS as a backup MX record a week or a few
days before migration, with a higher preference value than the OLD server
(primary MX), and ensuring its hostname resolves to the NEW server IP address.
Sender servers may cache DNS records and take time to refresh them after DNS
changes; adding the backup MX early gives them time to learn the NEW server
before cutover.

## Step 1: Upgrade EE on OLD server

Upgrade EE to the latest version on the OLD server and complete the upgrade:
[Upgrade EE](./upgrade.ee.html).

## Step 2: Install EE on NEW server

Follow [Install EE](./install.ee.html) to install the latest EE release on a
clean NEW server.

- You can request a free one-month trial license to complete installation on the
  NEW server. Replace it with your purchased license after migration.
- Select OpenLDAP as backend database.
- Select the same components as on the OLD server.
- Use the same first mail domain name as on the OLD server.
- Use the same LDAP suffix as on the OLD server.
- Do not make any changes after EE is installed, including adding mail accounts
  or changing server settings.

After EE is installed, stop `nginx`, `postfix` and `dovecot` services on the NEW
server:

```
systemctl stop nginx postfix dovecot
```

## Step 3: Export SQL databases and LDAP data on OLD server

Even with OpenLDAP backend, EE stores application data in MariaDB databases. Run
commands below as `root` on the OLD server to export all MariaDB databases except
`mysql`, then dump OpenLDAP data:

```
mkdir -p /root/ee-migration
mysql --defaults-file=/root/.my.cnf -NBe "SHOW DATABASES" \
    | grep -Ev '^(information_schema|performance_schema|mysql|sys)$' \
    | while read -r db; do
        mysqldump --defaults-file=/root/.my.cnf \
            --single-transaction --routines --triggers \
            --databases "${db}" > "/root/ee-migration/${db}.sql"
    done

bash /var/vmail/backup/backup_openldap.sh
ldif_file="$(ls -t /var/vmail/backup/ldap/*/*/*.ldif.bz2 | head -1)"
bunzip2 -c "${ldif_file}" > /root/ee-migration/ldap.ldif
```

Copy exported SQL files to the NEW server:

```
rsync -av -e "ssh -p 22" /root/ee-migration/ root@NEW_SERVER:/root/ee-migration/
```

Remember to replace `NEW_SERVER` (hostname or IP address of the NEW server) and
SSH port `22` with your actual values.

## Step 4: Import SQL databases on NEW server

Stop `iredmail` service on the NEW server, then import all exported SQL files:

```
systemctl stop iredmail
for sql_file in /root/ee-migration/*.sql; do
    mysql --defaults-file=/root/.my.cnf < "${sql_file}"
done
```

!!! warning

    Do not import the SQL database named `mysql`. It contains SQL usernames and
    passwords of the OLD server, which are different from those on the NEW
    server. Restoring it will break SQL authentication for almost all services.

DKIM keys are stored in SQL table `vmail.dkim`, so there is no need to
re-create DKIM keys or update DKIM DNS records.

## Step 5: Copy mailboxes and application data

Run `rsync` as `root` on the OLD server to copy everything under `/var/vmail/`
to the NEW server.

!!! note

    If your data is stored in a different directory, replace `/var/vmail/` with
    the actual path. Both source and destination paths must end with `/`.
    A trailing slash on the source copies the contents of the directory; without
    it, `rsync` copies the directory itself and creates an extra directory level
    at the destination. For the destination path, the trailing slash makes the
    target directory explicit.

```
rsync -av --numeric-ids --owner --group --perms --times -e "ssh -p 22" \
    /var/vmail/ root@NEW_SERVER:/var/vmail/
```

Remember to replace `NEW_SERVER` and SSH port `22` with your actual values.

This copies mailboxes and other application data such as Sieve rules and mlmmj
data. EE creates system accounts with fixed UIDs and GIDs, so even different
Linux distributions have the same UIDs and GIDs for the same system accounts,
and ownership is preserved correctly.

## Step 6: Copy custom settings, SSL cert and EE settings database

These data are stored under `/opt/iredmail/` on the OLD server:

- `/opt/iredmail/custom/`: custom settings.
- `/opt/iredmail/conf/`: EE settings database (`settings.db`), version file and
  brand files.
    - Make sure `iredmail` service is stopped on the OLD server before copying.
      Otherwise the copied `settings.db` may fail to open on the NEW server,
      causing `iredmail` service to fail to start.
- `/opt/iredmail/ssl/`: SSL certificate and key.
    - If the certificate was requested with
      [the built-in SSL certificate manager](./ee.cert.html), the certificate and
      private key are stored in the EE settings SQLite database
      (`/opt/iredmail/conf/settings.db`).
- `/opt/iredmail/bin/`: helper scripts.

Run commands below as `root` on the OLD server to stop `iredmail` and copy
`/opt/iredmail/` to the NEW server.

!!! attention

    Stopping `iredmail` service does not affect mail services such as POP3/IMAP,
    SMTP, Roundcube and SOGo.

!!! warning

    Do not copy the entire `/root/.iredmail/kv/` directory from the OLD server.
    It stores SQL and LDAP passwords generated on the OLD server, and the NEW
    server must keep its own SQL and LDAP root passwords.

```
systemctl stop iredmail
rsync -av --numeric-ids --owner --group --perms --times -e "ssh -p 22" \
    /opt/iredmail/ root@NEW_SERVER:/opt/iredmail/
```

Remember to replace `NEW_SERVER` and SSH port `22` with your actual values.

The OpenLDAP entries `cn=vmail` and `cn=vmailadmin` restored in Step 7 contain
the password hashes from the OLD server. Copy only these 4 files from OLD to NEW
so service configs use matching passwords:

```
rsync -av --numeric-ids --owner --group --perms --times -e "ssh -p 22" \
    /root/.iredmail/kv/ldap_vmail_password \
    /root/.iredmail/kv/ldap_vmail_password_hash \
    /root/.iredmail/kv/ldap_vmailadmin_password \
    /root/.iredmail/kv/ldap_vmailadmin_password_hash \
    root@NEW_SERVER:/root/.iredmail/kv/
```

Remember to replace `NEW_SERVER` and SSH port `22` with your actual values.

## Step 7: Restore OpenLDAP data on NEW server

Run commands below as `root` on the NEW server. The `iredmail` service is already
stopped. Stop `slapd`, remove the current OpenLDAP database files, initialize the
database, import the exported LDIF file, fix data ownership, and start `slapd`:

```
slapd_conf="/etc/openldap/slapd.conf"
ldap_data_dir="$(awk '$1=="directory" {print $2; exit}' "${slapd_conf}")"
systemctl stop slapd
rm -rf "${ldap_data_dir:?}"/*
systemctl start slapd
systemctl stop slapd
slapadd -f "${slapd_conf}" -l /root/ee-migration/ldap.ldif
chown -R ldap:ldap "${ldap_data_dir}"
systemctl start slapd
```

!!! note

    On Debian/Ubuntu, use `/etc/ldap/slapd.conf` as `slapd_conf` and
    `openldap:openldap` in `chown`.

## Step 8: Stop OLD mail services and sync new emails

Run commands below as `root` on the OLD server. The `iredmail` service was already
stopped in Step 6. Stop `nginx`, `postfix` and `dovecot`, then sync `/var/vmail/`
again to copy any new emails received after Step 5.

!!! warning

    - While these services are stopped, mail users cannot access their mailboxes
      and the mail server cannot receive new emails. The SMTP protocol is designed
      with automatic retry, so remote mail servers retry delivery automatically
      and no new emails will be lost.
    - Be careful: `--delete` is added to the `rsync` command in this step. It
      removes files under `/var/vmail/` on the NEW server that do not exist on
      the OLD server, so the NEW server data exactly matches the OLD server.

!!! attention

    This is an incremental sync that only copies new emails received after
    Step 5, so it takes much less time than the initial full copy.

```
systemctl stop nginx postfix dovecot
rsync -av --numeric-ids --owner --group --perms --times --delete -e "ssh -p 22" \
    /var/vmail/ root@NEW_SERVER:/var/vmail/
```

Remember to replace `NEW_SERVER` and SSH port `22` with your actual values.

## Step 9: Reload settings and re-perform full deployment

Start `iredmail`, `nginx`, `dovecot` and `postfix` services on the NEW server to
reload the copied settings under `/opt/iredmail/conf/`:

```
systemctl start iredmail nginx dovecot postfix
```

Login to the EE web UI on the NEW server (default
`https://<NEW_SERVER>/admin/`) as the global admin account used on the OLD
server. The SQL databases and LDAP data were restored, so the global admin
account and password are the same as on the OLD server.

Click `Deployments` on left sidebar, then click `Re-perform full deployment` to
apply custom settings and regenerate all config files.

## Step 10: Post-migration tasks

- If you installed EE with a trial license, click the `License` button in the
  top-right corner and replace it with your purchased license key.
- If the NEW server uses a new IP address, update the DNS records (A/AAAA, MX,
  SPF, PTR, etc.) to point to it. DKIM DNS records do not need changes.
- Before shutting down the OLD server, verify account login, Webmail, incoming
  and outgoing emails, and mail queue on the NEW server. Keep the OLD server
  offline after cutover to avoid split mail delivery.

That's all.
