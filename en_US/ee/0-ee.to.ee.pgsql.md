# Migrate iRedMail Enterprise Edition to a new server (PostgreSQL backend)

[TOC]

!!! warning

    This is still a DRAFT document, it may miss some other important changes.

!!! attention

    This tutorial is for the PostgreSQL backend. For other backends, see [MariaDB](./ee.to.ee.mariadb.html) and [OpenLDAP](./ee.to.ee.openldap.html).

## Summary

1. A week or a few days before migration, we recommend adding the NEW server as
   a backup MX in DNS.
2. Upgrade EE to the latest version on the OLD server.
3. Install the latest EE release on a clean NEW server with the same components
   and first mail domain.
4. Export SQL databases on the OLD server and copy exported files to the NEW
   server.
5. Import SQL databases on the NEW server.
6. Copy mailboxes, application data, custom settings, SSL certificate and EE
   settings database from OLD to NEW.
7. Stop `nginx`, `postfix` and `dovecot` on the OLD server, then sync mailboxes
   again to the NEW server.
8. Start EE and re-perform full deployment on the NEW server.
9. Verify the NEW server and update license and DNS records if needed.

## Requirements

- This migration procedure is for the PostgreSQL backend. For other backends, see [MariaDB](./ee.to.ee.mariadb.html) and [OpenLDAP](./ee.to.ee.openldap.html).
- Both OLD and NEW servers run the same latest EE release.
- Both servers use PostgreSQL as backend database.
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
- Select PostgreSQL as backend database.
- Select the same components as on the OLD server.
- Use the same first mail domain name as on the OLD server.
- Do not make any changes after EE is installed, including adding mail accounts
  or changing server settings.

After EE is installed, stop `nginx`, `postfix` and `dovecot` services on the NEW
server:

```
systemctl stop nginx postfix dovecot
```

## Step 3: Export SQL databases on OLD server

Run commands below as `root` on the OLD server to export all application
databases:

```
mkdir -p /root/ee-migration
for db in $(su - postgres -c "psql -Atc \"
    SELECT datname
      FROM pg_database
     WHERE datistemplate = false
       AND datname <> 'postgres'
     ORDER BY datname
\""); do
    su - postgres -c "pg_dump --clean ${db}" > "/root/ee-migration/${db}.sql"
done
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
    db="$(basename "${sql_file}" .sql)"
    su - postgres -c "psql -d ${db}" < "${sql_file}"
done
```

!!! warning

    Do not use `pg_dumpall` or restore PostgreSQL roles from the OLD server. It
    contains SQL usernames and passwords of the OLD server, which are different
    from those on the NEW server. Restoring them will break SQL authentication
    for almost all services.

DKIM keys are stored in table `dkim` in the `vmail` database, so there is no
need to re-create DKIM keys or update DKIM DNS records.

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

    Do not copy `/root/.iredmail/kv/` from the OLD server. It stores the SQL
    passwords generated on the OLD server. The NEW server must keep its own
    passwords generated during installation.

```
systemctl stop iredmail
rsync -av --numeric-ids --owner --group --perms --times -e "ssh -p 22" \
    /opt/iredmail/ root@NEW_SERVER:/opt/iredmail/
```

Remember to replace `NEW_SERVER` and SSH port `22` with your actual values.

## Step 7: Stop OLD mail services and sync new emails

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

## Step 8: Reload settings and re-perform full deployment

Start `iredmail`, `nginx`, `dovecot` and `postfix` services on the NEW server to
reload the copied settings under `/opt/iredmail/conf/`:

```
systemctl start iredmail nginx dovecot postfix
```

Login to the EE web UI on the NEW server (default
`https://<NEW_SERVER>/admin/`) as the global admin account used on the OLD
server. The SQL databases were restored, so the global admin account and
password are the same as on the OLD server.

Click `Deployments` on left sidebar, then click `Re-perform full deployment` to
apply custom settings and regenerate all config files.

## Step 9: Post-migration tasks

- If you installed EE with a trial license, click the `License` button in the
  top-right corner and replace it with your purchased license key.
- If the NEW server uses a new IP address, update the DNS records (A/AAAA, MX,
  SPF, PTR, etc.) to point to it. DKIM DNS records do not need changes.
- Before shutting down the OLD server, verify account login, Webmail, incoming
  and outgoing emails, and mail queue on the NEW server. Keep the OLD server
  offline after cutover to avoid split mail delivery.

That's all.
