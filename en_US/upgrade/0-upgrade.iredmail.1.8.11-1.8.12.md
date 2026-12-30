# Upgrade iRedMail from 1.8.11 to 1.8.12

!!! attention

    - iRedMail team recommends [iRedMail Enterprise Edition](https://www.iredmail.org/ee.html) for deploying new email server.
    - Check out the lightweight on-premises email archiving software developed by iRedMail team: [Spider Email Archiver](https://spiderd.io/).

[TOC]

!!! note "Remote Upgrade Assistance"

    Check out our [remote upgrade support](https://www.iredmail.org/support.html) if you need assistance.

## ChangeLog

- Nov 27, 2026: initial publish.
- Dec 16, 2026: restrict Dovecot master socket permissions. Reported by Muhammad Subhan.
- Dec 30, 2026: restrict Dovecot config and backup file permissions.
- Dec 30, 2026: update iRedAPD, iRedAdmin, netdata and mlmmjadmin.

## General (All backends should apply these changes)

### Update `/etc/iredmail-release` with new iRedMail version number

iRedMail stores the release version in `/etc/iredmail-release` after
installation, it's recommended to update this file after you upgraded iRedMail,
so that you can know which version of iRedMail you're running. For example:

```
1.8.12
```

### Upgrade iRedAPD (Postfix policy server) to the latest stable release (6.8)

Please follow below tutorial to upgrade iRedAPD to the latest stable release:
[Upgrade iRedAPD to the latest stable release](./upgrade.iredapd.html)

### Upgrade mlmmjadmin to the latest stable release (3.7)

Please follow below tutorial to upgrade mlmmjadmin to the latest stable release:
[Upgrade mlmmjadmin to the latest stable release](./upgrade.mlmmjadmin.html)

### Upgrade iRedAdmin (open source edition) to the latest stable release (2.9)

Please follow below tutorial to upgrade iRedAdmin to the latest stable release:
[Upgrade iRedAdmin to the latest stable release](./migrate.or.upgrade.iredadmin.html).

### Upgrade netdata to the latest stable release (v2.13.2)

If you have netdata installed, you can upgrade it by following this tutorial:
[Upgrade netdata](./upgrade.netdata.html).

### [SECURITY] Restrict Dovecot master socket permissions

iRedMail 1.8.11 and earlier ship world-writable (`0666`) Dovecot master
sockets. Please restrict them to the intended service accounts:

- `auth-master`: `vmail:vmail 0660`, for both Dovecot 2.3 and 2.4.
- `imap-master`: `dovecot:dovecot 0600`, for Dovecot 2.4 only. This is a
  trusted file-descriptor passing interface used by `imap-hibernate`.

The Dovecot config file is `/etc/dovecot/dovecot.conf` on Linux, and
`/usr/local/etc/dovecot/dovecot.conf` on FreeBSD and OpenBSD. Back it up before
modifying (on FreeBSD and OpenBSD, replace `/etc/dovecot` by
`/usr/local/etc/dovecot` in this command):

```
cp /etc/dovecot/dovecot.conf{,.bak}
chmod 0600 /etc/dovecot/dovecot.conf.bak
```

#### Update `auth-master` (all Dovecot versions)

Find the `unix_listener auth-master` block in `service auth` and set its mode
to `0660`:

```
unix_listener auth-master {
    user = vmail
    group = vmail
    mode = 0660
}
```

#### Update `imap-master` (Dovecot 2.4 only)

Find the `unix_listener imap-master` block in `service imap` and update its
owner, group, and mode:

```
unix_listener imap-master {
    user = dovecot
    group = dovecot
    mode = 0600
}
```

Validate the Dovecot config and restart the service:

```
doveconf -n
systemctl restart dovecot
```

On FreeBSD, run `service dovecot restart` instead. On OpenBSD, run
`rcctl restart dovecot`.

### [SECURITY] Restrict Dovecot config and backup file permissions

With Dovecot 2.4, `dovecot.conf` contains the password of SQL user
`vmailadmin` (or `iredadmin` with the OpenLDAP backend) and the LDAP bind
password. The file must not be readable by other local users.

Set its owner and group to `root:vmail` and mode to `0640`. The `vmail` group
needs read access because Postfix runs the Dovecot LDA as the `vmail` user.
Also restrict all backup copies of this file to mode `0600`.

On FreeBSD and OpenBSD, replace `/etc/dovecot` by `/usr/local/etc/dovecot` in
these commands:

```
chown root:vmail /etc/dovecot/dovecot.conf
chmod 0640 /etc/dovecot/dovecot.conf

for file in /etc/dovecot/dovecot.conf.*; do
    [ -f "${file}" ] && chmod 0600 "${file}"
done
```

Run `doveconf -n` as root afterwards to verify that Dovecot can read the config.

### [SECURITY] Fix Nginx config files for Roundcube webmail

Nginx config files shipped in iRedMail 1.8.11 and earlier releases allow
clients to download arbitrary files (including PHP source code) under
Roundcube's installation directory by accessing URL `/mail/static.php/<path>`
(`/static.php/<path>` for the subdomain setup). Please follow steps below to
fix it.

With default iRedMail configuration, only Roundcube's own application files
(PHP source code, templates, localization files, etc.) could be downloaded; no
user data, email messages, credentials, or other privacy or confidential
information were exposed.

!!! note

    - If you use a custom Roundcube base URI (`/mail/` by default) or
      installation directory, please adjust the blocks below.
    - On FreeBSD, the Nginx config files are under
      `/usr/local/etc/nginx/templates/`, and Roundcube is installed under
      `/usr/local/www/roundcube`.

Backup the config files before modifying:

```
cp /etc/nginx/templates/roundcube.tmpl{,.bak}
cp /etc/nginx/templates/roundcube-subdomain.tmpl{,.bak}
```

The `composer.*` deny rule in these config files is incorrect in iRedMail
1.8.11 and earlier: `composer\.*` matches `composer` followed by zero or more
dots, so `composer.json` and `composer.lock` are not blocked by Nginx.
Roundcube's `static.php` already rejects these files, but the rule should be
fixed for defense in depth.

The `static.php` `location` block must also be replaced so Nginx no longer
serves files under the installation directory directly.

#### Update `/etc/nginx/templates/roundcube.tmpl`

Find the two `location` lines below:

```
location ~ ^/mail/(.*\.md|composer\.*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
location ~ ^/mail/static.php/(.*\.md|composer\.*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
```

Replace them with the two lines below (the `composer` rule is fixed):

```
location ~ ^/mail/(.*\.md|composer\..*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
location ~ ^/mail/static.php/(.*\.md|composer\..*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
```

Then find the `location` block below:

```
location ~ ^/mail/static.php/(.*) {
    include /etc/nginx/templates/hsts.tmpl;
    alias /opt/www/roundcubemail/$1;
}
```

Replace it by the block below:

```
# Serve static content through PHP: `static.php` validates requested paths, files
# under the installation directory must not be served by Nginx directly.
location ~ ^/mail/static\.php(/|$) {
    include /etc/nginx/templates/hsts.tmpl;
    include /etc/nginx/templates/fastcgi_php.tmpl;

    fastcgi_split_path_info ^(.+?\.php)(/.+)$;
    fastcgi_param SCRIPT_FILENAME /opt/www/roundcubemail/public_html/static.php;
    fastcgi_param PATH_INFO $fastcgi_path_info;
}
```

#### Update `/etc/nginx/templates/roundcube-subdomain.tmpl`

Find the two `location` lines below:

```
location ~ ^/(.*\.md|composer\.*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
location ~ ^/static.php/(.*\.md|composer\.*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
```

Replace them with the two lines below (the `composer` rule is fixed):

```
location ~ ^/(.*\.md|composer\..*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
location ~ ^/static.php/(.*\.md|composer\..*|INSTALL|LICENSE|Makefile|UPGRADING)$ { deny all; }
```

Then find the `location` block below:

```
location ~ ^/static.php/(.*) {
    include /etc/nginx/templates/hsts.tmpl;
    alias /opt/www/roundcubemail/$1;
}
```

Replace it by the block below:

```
# Serve static content through PHP: `static.php` validates requested paths, files
# under the installation directory must not be served by Nginx directly.
location ~ ^/static\.php(/|$) {
    include /etc/nginx/templates/hsts.tmpl;
    include /etc/nginx/templates/fastcgi_php.tmpl;

    fastcgi_split_path_info ^(.+?\.php)(/.+)$;
    fastcgi_param SCRIPT_FILENAME /opt/www/roundcubemail/public_html/static.php;
    fastcgi_param PATH_INFO $fastcgi_path_info;
}
```

Test the Nginx config and restart Nginx service:

```
nginx -t
systemctl restart nginx
```

On FreeBSD, run `service nginx restart` instead. On OpenBSD, run
`rcctl restart nginx`.

After restarting Nginx, accessing
`https://<server>/mail/static.php/program/include/rcmail.php` should return
`404 Not Found` instead of the PHP source code, and
`https://<server>/mail/static.php/composer.json` should return `403 Forbidden`.
For the subdomain setup, use the corresponding URLs without the `/mail/`
prefix.
