# ChangeLog of iRedMail Enterprise Edition

| Version | Release Date ||
|---|---|---|
| [v1.9.1](#v1.9.1) | 2026-12-31 | Security fixes: iRedAPD 6.8, milter v1.9.1, SOGo v5.12.15. |
| [v1.9.0](#v1.9.0) | 2026-12-25 | Security fixes: Golang v1.27.5, Adminer 6.3.4, and multiple security hardening fixes. |
| [v1.8.7](#v1.8.7) | 2026-11-23 | Security fixes: Roundcube v1.7.7, Golang v1.27.4. |
| [v1.8.6](#v1.8.6) | 2026-11-09 | Security fixes: Roundcube v1.7.6, SOGo 5.12.13, Golang v1.27.3. |
| [v1.8.5](#v1.8.5) | 2026-10-19 | Roundcube 1.7.5 security fix. |
| [v1.8.4](#v1.8.4) | 2026-09-10 | Roundcube 1.7.4 security fix. |
| [v1.8.3](#v1.8.3) | 2026-08-10 | Roundcube 1.7.3 security fix. |
| [v1.8.2](#v1.8.2) | 2026-08-04 | |
| [v1.8.1](#v1.8.1) | 2026-07-15 | |
| [v1.8.0](#v1.8.0) | 2026-07-10 | |
| [v1.7.5](#v1.7.5) | 2026-07-07 | Roundcube security fix. |
| [v1.7.4](#v1.7.4) | 2026-05-25 | Roundcube / SOGo security fix. |
| [v1.7.3](#v1.7.3) | 2026-05-08 | Golang v1.26.3 security fix. |
| [v1.7.2](#v1.7.2) | 2026-04-10 | Golang v1.26.2 security fix. |
| [v1.7.1](#v1.7.1) | 2026-03-30 | Roundcube security fix. |
| [v1.7.0](#v1.7.0) | 2026-03-26 | Roundcube security fix. |
| [v1.6.2](#v1.6.2) | 2026-02-09 | Roundcube security fix. |
| [v1.6.1](#v1.6.1) | 2026-01-16 ||
| [v1.6.0](#v1.6.0) | 2025-12-29 | Roundcube security fix. |
| [v1.5.1](#v1.5.1) | 2025-09-29 ||
| [v1.5.0](#v1.5.0) | 2025-09-08 | Z-Push security fix. |
| [v1.4.0](#v1.4.0) | 2025-07-11 ||
| [v1.3.1](#v1.3.1) | 2025-06-03 | Roundcube security fix. |
| [v1.3.0](#v1.3.0) | 2025-05-22 ||
| [v1.2.1](#v1.2.1) | 2025-04-04 ||
| [v1.2.0](#v1.2.0) | 2025-04-03 ||
| [v1.1.0](#v1.1.0) | 2025-03-11 ||
| [v1.0.2](#v1.0.2) | 2025-02-20 ||
| [v1.0.1](#v1.0.1) | 2025-01-26 ||
| [v1.0.0](#v1.0.0) | 2025-01-24 ||
| [v1.0-beta9](#v1.0-beta9) | 2024-12-12 ||
| [v1.0-beta8](#v1.0-beta8) | 2024-09-14 ||
| [v1.0-beta7](#v1.0-beta7) | 2024-08-02 ||
| [v1.0-beta6](#v1.0-beta6) | 2024-05-31 ||
| [v1.0-beta5](#v1.0-beta5) | 2024-05-08 ||
| [v1.0-beta4](#v1.0-beta4) | 2024-04-26 ||

<br/>

- [Introduce EE](https://www.iredmail.org/ee.html)
- [Install EE](./install.ee.html)
- [Upgrade EE](./upgrade.ee.html)
- [Best Practice](https://docs.iredmail.org/ee.best.practice.html)
- [Replicate mail accounts from Microsoft Active Directory](./ee.ad.html)
- [Use a Remote MySQL/MariaDB server as backend database](./ee.remote.mysql.html)
- Migrate to a new EE server:
    - [MariaDB backend](./ee.to.ee.mariadb.html)
    - [PostgreSQL backend](./ee.to.ee.pgsql.html)
    - [OpenLDAP backend](./ee.to.ee.openldap.html).

## v1.9.1, Dec 31, 2026 {: #v1.9.1 }

- Improvements:
    - [web] Allow a local part without a domain as the notification SMTP username.
      Thanks to Giorgio Monticelli for the report.

- Fixed issues:
    - Duplicate logrotate config file for MariaDB on Debian.
      Thanks to Marc Adank for the report.
    - [web] Properly encode email addresses in URL path and query parameters on
      account, activity, quarantine, and self-service pages.
    - [openldap] Strip leading and trailing whitespace from LDAP bind password
      files to avoid authentication failures caused by trailing newlines.
      Thanks to SWAMP for the report.
    - [dovecot] Improper systemd service file causes stopping Dovecot when
      MariaDB, PostgreSQL, or OpenLDAP is stopped or upgraded.
      Thanks to Giorgio Monticelli for the report.

- Updated packages:
    - iRedAPD 6.8. Fixes one CRITICAL security vulnerability. Thanks to
      Sam Wallace (thecasual@GitHub) for the report and tests.
    - milter v1.9.1:
        - Update dependent packages which address security vulnerabilities.

## v1.9.0, Dec 25, 2026 {: #v1.9.0 }

- Built with Golang v1.27.5, which includes security fixes in the standard
  library. See <https://go.dev/doc/devel/release#go1.27.5> for details.
- Security fixes:
    - Update Adminer (6.3.4).
    - [web] Hardened session handling to prevent session fixation.
    - [web] Improved permission checks for domain ownership verification and
      alias migration.
    - [nginx] Hardened access rules for Roundcube static files and sensitive
      files.
      Thanks to Florian Klug-Göri (florian.st.klug@) for the report.
    - [dovecot] Restricted access to internal service sockets.
      Reported by Muhammad Subhan.
    - [dovecot] Hardened permissions of configuration files and backups that
      contain sensitive credentials.
    - [milter] Hardened permissions of migration scripts and temporary files
      that may contain sensitive information.
    - [playbooks] Hardened permissions of temporary files that may contain
      sensitive information.
    - [sogo] Hardened permissions of credential files and their backups.
    - [openldap] Improved LDAP access controls for self-service account updates.
      Supported self-service password, forwarding, and personal preference
      updates remain available.

- Breaking changes:
    - Removed support for Debian 11 (bullseye).
        - The PHP version shipped by Debian 11 (PHP 7.4) is too old.
        - Debian 11 reached end of life on 2026-08-31 (end of LTS), it no longer
          receives security updates.
        - Please upgrade to Debian 12 or later as soon as possible. After the
          upgrade, login to EE web UI as global admin, then click
          `Deployments` -> `Re-perform full deployment` to regenerate
          configuration files for Debian 12.
    - Ubuntu 20.04 support will be removed in the next release.
        - Please upgrade to Ubuntu 22.04 as soon as possible, preferably
          Ubuntu 24.04. After the upgrade, login to EE web UI as global admin,
          then click `Deployments` -> `Re-perform full deployment` to
          regenerate configuration files for the new OS release.

- API changes:
    - Query parameter `ip` has been removed from `GET /api/f2b/banned`, use
      `keyword` instead.

- Self Update:
    - EE v1.9.0 adds built-in self-update for non-container installations.
      When the license server reports that a new EE version is available, a
      "New version is available" banner is displayed at the top of admin pages.
      Clicking the `Upgrade` button and then `Apply` updates the binary,
      restarts EE, and automatically runs the upgrade playbook to upgrade
      software and regenerate configuration files. There is no need to
      manually download and replace the binary from the command line.

- New Feature:
    - [web] Advanced search filters on the `SMTP Sessions` page, including
      exact and wildcard matching and clear-filter controls.
    - [milter] Automatically expand the SPF records of configured sender
      domains into greylisting IP/CIDR whitelists and refresh them every two
      hours. Existing iRedAPD greylisting whitelist domains are migrated
      during upgrade. Whitelist domains can be managed on the
      `Anti Spam/Virus` -> `Greylisting` page with add/remove actions and
      paginated search.
    - [ad] Replicate per-user alias addresses from a configurable LDAP
      attribute of an account resource. Disabled by default.

- Improvements:
    - [nginx/dovecot] Modernize the default TLS configuration. TLS 1.2 now
      uses only ECDHE cipher suites with AEAD (ChaCha20-Poly1305 or AES-GCM)
      for both RSA and ECDSA certificates. This removes legacy CBC suites,
      reducing exposure to CBC padding-oracle implementation flaws, and
      finite-field DHE suites, reducing handshake and DH-parameter maintenance
      overhead while preserving forward secrecy.
      ECDHE groups are explicitly set to X25519, P-256 and P-384 on all
      supported systems, providing consistent, widely supported defaults for
      Nginx and Dovecot instead of relying on library-specific group selection.
      Clients which support only the removed cipher suites or other ECDH groups
      must add support for the new defaults to connect.
    - [netdata] Disable more unused plugins by default.
    - [amavisd] Remove deprecated variable `$sa_spam_modifies_subj`.
      Thanks to Marc Adank.
    - [fail2ban] Hardened bundled fail2ban management scripts.
    - [dovecot] Set `process_limit = 0` for the Dovecot `fts-xapian` indexer
      worker, as required by fts-xapian.
    - [web] Able to set per-user sender identities. The iRedAPD
      `ALLOWED_LOGIN_MISMATCH_SENDERS` setting cannot be migrated automatically;
      administrators must manually migrate it to per-user sender identities.
    - [web] Alias addresses on user and mailing list profile pages are now
      managed in a table with per-address removal, and new addresses are added
      through the `Add alias addresses` dialog. Alias addresses managed by the
      global admin are shown as read-only.
    - [web] Allow enabling and disabling domain and mailing list on account list
      pages by clicking the account status icon.
    - [web] Banned IP addresses page: able to search banned IP addresses by
      keyword (IP address, hostname or country, case-insensitive), and
      "Unban all matched IPs" only unbans the matched addresses.
    - [web] Allow specifying a custom DNS server (address, port, timeout) for
      domain DNS queries.
    - [web] Show `Secure connection` status of the LDAP server on the account
      resource list page.
    - [web] Reversed the toggle logic of several options, default is now Enable
      (was Disable):
        - `Server Settings` -> `IMAP / POP3 Services`:
            - `Do not create default IMAP folders` -> `Create default IMAP folders`
        - `Server Settings` -> `SOGo Groupware`:
            - `Disallow users to change passwords` -> `Allow users to change passwords`
        - `Anti Spam/Virus` -> `Spam/Virus Scanning`
            - `Disable spam scanning` -> `Enable spam scanning`
            - `Disable virus scanning` -> `Enable virus scanning`
    - [web] Log an event when an account is enabled or disabled.
    - [web] S/MIME signing now supports RSA and EC private keys in PKCS#1,
      SEC1, and PKCS#8 formats, and correctly handles leaf-only, out-of-order,
      and multi-certificate chains.
    - [web] Global search returns more matching data with improved result
      display and pagination.
    - [web] Membership and Forwarding cards on the user profile page now show
      item count badges.
    - [sogo] Honor the ActiveSync client's requested sync window size instead
      of forcing 100 items.
    - [milter] SMTP notification settings are now written to the milter
      configuration file, and obsolete SMTP notification fields are removed
      from `System Settings` after migration.
    - [iredapd] Restored iRedAPD as an optional component.
    - [web] Setup and component pages now enforce PHP Support when Roundcube,
      Adminer, or Z-Push is enabled.
    - [docker] Use Debian 13 as the base image and add an Ubuntu-based
      Dockerfile.
    - [docker] Disable EE self-update in all-in-one container deployments.

- Fixed issues:
    - [milter] Keep greylisting whitelist records independent when multiple
      domains resolve to the same IP address, and isolate manual records from
      automatically managed records.
    - [milter] Do not mark iRedAPD greylisting whitelist domain migration as
      complete when the migration fails, so a later run can retry it.
    - [web] Greylisting whitelist domain search now trims surrounding
      whitespace, matches case-insensitively, and treats `%`, `_`, and `\`
      as literal characters instead of SQL LIKE wildcards.
    - [playbooks] Fixed milter plugin, firewall and iRedMail tips template
      rendering with gonja v2.10.
    - [playbooks] Display the playbook version in `iRedMail.tips` as an
      integer instead of in scientific notation.
    - [iredapd] Per-user sender identities are no longer rejected by the
      legacy sender login mismatch plugin.
    - [web] Mailing list and mail alias selectors on domain and user profile
      pages now paginate accounts and preserve selections across pages,
      instead of displaying only the first 50.
    - [web] Fixed the pagination controls of the mailing list and mail alias
      membership selectors on the user profile page, so memberships beyond the
      first 50 can be viewed and selected.
    - [web] Firewall Rules section and its navigation link on the Server
      Settings page now render according to whether the Firewall component is
      enabled, and navigating to the `#firewall-rules` anchor scrolls to the
      section.
    - [web] Fixed the whitelist/blacklist tooltip actions on Sent Mails,
      Received Mails, Quarantined Mails, and SMTP Sessions pages, including
      the corresponding self-service pages. Quarantine release/delete actions
      are now shown only for quarantined messages.
    - [web] Fixed an SQL connection leak while querying the remote MariaDB
      server version.
    - [fail2ban] Improved `sshd` jail port detection for non-standard SSH ports.
    - [amavisd] Reduce child timeout to 280 seconds, slightly shorter than
      amavisd-milter (300 seconds).
    - [dovecot] Not set correct user to run indexer.
      Thanks Kordian Sawikowski for the report.
    - [dovecot] Disable decoding attachment to text for indexing in Dovecot 2.4.
      Thanks Kordian Sawikowski for the report.
    - Dovecot may start before MariaDB in some cases.
      Thanks Dominic Caputo for the report.
    - [Ubuntu] Remove the `/etc/logrotate.d/mysql-server` config file previously
      generated by EE, because Ubuntu ships `/etc/logrotate.d/mariadb` which
      defines the same log files, and the duplicate config caused logrotate to
      skip rotating MariaDB logs.
    - [ad] SOGo cannot connect to an Active Directory server with secure connection.
    - [ad] Missing Dovecot parameter required for TLS secure connection.
    - [ad] Mail alias accounts replicated from AD groups now honor the
      `Show accounts in the global address book on the webmails` setting of the
      AD account resource, instead of always showing in the webmail address
      book.
    - [fail2ban] Fixed handling of banned IP records with country names
      containing special characters (e.g. `Lao People's Democratic Republic`).
    - [amavisd] Not set proper max connections in Amavisd-milter config file.
      Thanks to @marketify.
    - [web] Fixed mailbox quota enforcement for domain admins.
    - [openldap] Fixed mailbox quota enforcement when creating or updating mail
      users.
    - [web] Saving a domain profile as a domain admin could incorrectly
      recalculate mailbox and mailing list limits using the alias quota,
      preventing the admin from creating mail users or mailing lists in managed
      domains when aliases were not allowed. Mailing list quota checks also
      used the alias limit instead of the mailing list limit.
    - [web] A domain admin could not open their own user profile page if their
      email address belonged to a domain they did not manage (e.g.
      `admin@a.io` manages only `b.io`).
    - [web] Clicking `Add domain` on the user profile page did not open modal
      window for adding domain.
    - [web] Domain admins could not configure `Disabled mail services` for
      domains they manage, because the setting was only visible to global
      admins.
    - [web] Whitelist/blacklist entries now always resolve to the primary
      account: alias domains are stored as their primary domain, and
      per-account alias addresses are stored as their primary address.
    - [web] A deployment is no longer reported as failed when the iredmail
      service restarts during deployment: gRPC `Canceled` errors are now
      treated as successful completion instead of showing an error in the
      deployment log.
    - [web] Deployment command execution failures are now displayed in the
      deployment log, and progress updates no longer trigger a JavaScript
      error before the first log entry.
    - [web] Deployment log timings were displayed as garbled text, e.g.
      `[1Âµs]` instead of `[1µs]`.
    - The service failed to start when the deployment daemon was slower than
      the client to come up: the client gave up after about one second and
      systemd kept restarting it. The retry window is now long enough to cover
      daemon startup, and the daemon process is reaped on exit.
    - [api] Unable to set or remove per-user BCC address with the parameters
      previously shown in API doc.
    - [autodiscover] Fix the `The Response element in the payload was null` error.
      Thanks Kevin Bouwknegt for the report.
    - [web] Domain admins could not access the domain list due to an
      incorrect permission check.
    - [amavisd] Correct the value stored in `policy.spam_subject_tag`.
    - [milter] Restart milter after the server hostname changes.
    - [web] Correct sender counts in Dashboard `Top Senders`.
    - [roundcube,sogo] Fixed IMAP/IMAPS selection and connection to follow the
      IMAP service switches instead of the POP3 switches, including using
      IMAPS (port 993) when IMAP (port 143) is disabled.
    - [web] Adding same-domain aliases no longer duplicates existing
      cross-domain alias addresses for users and mailing lists.
    - [license] Fix concurrent license status access and improve license
      check failure and cache error reporting.
    - [postfix] Do not enable `smtpd_tls_dh1024_param_file` on Debian 13.
    - [web] Saving a user or domain throttle with 0 (unlimited) no longer
      leaves the throttle switch disabled until the page is refreshed.
    - [backup] Restore backup tasks for MariaDB, PostgreSQL, OpenLDAP, and SOGo.
    - [web] Mail sent to per-user alias addresses on alias domains now appears
      in Dashboard, Received Mails, and SMTP session statistics.
    - [web] Adding or editing OpenLDAP or Samba account resources no longer
      opens the Active Directory dialog.
    - [nginx] Remove generated PHP configuration when PHP Support is disabled.
    - [dovecot] Run scheduled FTS index optimization as `vmail` and remove
      obsolete root cron jobs.
    - Not remove cron jobs while removing Roundcube component.
    - [roundcube] Fixed failure to remove Roundcube on PostgreSQL due to
      remaining privileges on the `vmail.mailbox` table.
    - [web] Discarding changes on Server Settings and Components pages now
      refreshes the page to show the currently deployed settings.
    - Minor web UI tweaks and fixes.

- Updated packages:
    - [Adminer 6.3.4](https://github.com/vrana/adminer/releases/tag/v6.3.4)
      upgrades from 6.3.0 and includes upstream security fixes.
    - Alpine.js 3.17.6
    - Z-Push 2.7.7
    - milter v1.9.0:
        - New plugin: `reject_sender_login_mismatch`, enabled by default. It replaces
          iRedAPD plugin `reject_null_sender` and `reject_sender_login_mismatch`.
            - For smtp authenticated senders, an authenticated user is allowed to send
              email as:
                - the user's own address and its per-user alias addresses;
                - addresses explicitly authorized in the `authorized_senders` table
                  (SQL backends) or the `authorizedSender` attribute (OpenLDAP).
        - `throttle` plugin now sends a notification email to `root@<server hostname>`
          when a throttle limit is exceeded.
            - Only one notification email is sent for the affected account and the
              same throttle rule within one throttle period.
        - Supports non-SMTP sessions (`non_smtpd_milters`).
        - SQL schema v8:
            - New column `greylisting_whitelists.source_domain`.
            - Include `source_domain` in the `greylisting_whitelists` unique index so
              multiple domains can share the same IP address or network independently.
            - New table `greylisting_whitelist_domains`.
        - Improve stability by recovering from milter session panics and logging the error.
        - Update dependent packages and rebuild with Golang v1.27.5.
        - Fixed issues:
            - Prefer the DKIM key of the domain in the `From:` header for delegated
              sender identities to keep DKIM aligned with DMARC. The SMTP envelope
              sender (`MAIL FROM`) domain is no longer used for DKIM key
              selection. ([milter#183](https://github.com/iredmail/milter/issues/183))

## v1.8.7, Nov 23, 2026 {: #v1.8.7 }

- Security update: Golang (1.27.4), Roundcube (1.7.7).
- Updated packages:
    - [Roundcube webmail 1.7.7](https://roundcube.net/news/2026/11/23/security-updates-1.6.22-and-1.7.7),
      fixes 12 security vulnerabilities.

## v1.8.6, Nov 9, 2026 {: #v1.8.6 }

- Security update: Golang (1.27.3), Roundcube (1.7.6), SOGo (5.12.13).
- Updated packages:
    - [Roundcube webmail 1.7.6](https://roundcube.net/news/2026/11/09/security-updates-1.6.21-and-1.7.6),
      fixes 17 security vulnerabilities.
    - [SOGo v5.12.13](https://www.sogo.nu/news/2026/sogo-v51213-released.html),
      fixes 7 security vulnerabilities.
    - [Adminer 6.3.0](https://github.com/vrana/adminer/releases/tag/v6.3.0)

## v1.8.5, Oct 19, 2026 {: #v1.8.5 }

- Updated packages:
    - [Roundcube webmail 1.7.5](https://roundcube.net/news/2026/10/19/security-updates-1.6.20-and-1.7.5),
      addresses 20 security vulnerabilities.
    - [SOGo v5.12.12](https://www.sogo.nu/news/2026/sogo-v51212-released.html), fixes one security vulnerability.
    - [Adminer 6.1.2](https://github.com/vrana/adminer/releases/tag/v6.1.2)
    - iRedAPD 6.4

## v1.8.4, Sep 10, 2026 {: #v1.8.4 }

- Breaking changes:
    - Throttling is now handled by milter program instead of iRedAPD. RESTful
      API interface for managing throttle settings has been changed too, please
      read [API doc](https://www.iredmail.org/ee/api/#/Throttle) for more details.

- Web UI: Several anti-spam related configurations have been moved to new menu
  `Anti Spam/Virus` on left sidebar, including `Spam Policy`, `Spam/Virus
  Scanning`, `Whitelists and Blacklists`, `Greylisting`, `Throttling`.

- Improvements:
    - Allows setting passwords to never expire for all users in the domain.
    - Log and display detailed info of removed mailbox on `Activities` page,
      including mailbox size, number of messages, scheduled date, mailbox path.
    - Display MariaDB/MySQL database names and sizes on `Dashboard` page.
    - ISC BIND now loads extra config snippet file: `/opt/iredmail/custom/bind/named.conf.local`.
      Thanks to Marc Adank.
    - Searching now queries per-account alias addresses too, returns the
      primary accounts.
      Thanks to Valentin.
    - Count discarded smtp sessions on `Dashboard` -> `Statistics`.
      Thanks to Robert@kuakawa.
    - Count smtp sessions and total recipients of sent emails on `Dashboard` -> `Statistics`.
    - Translate filter terms on `Activities` page.

- Fixed issues:
    - [playbook] Not create DKIM key for first mail domain for PostgreSQL backend.
    - [playbook] SOGo password policies (`Server Settings` -> `SOGo Groupware`) were not
      actually applied in SOGo config file.
      Thanks to preiss@.
    - [playbook] Not create SQL columns `alias.show_in_address_book` and
      `maillists.show_in_address_book` for SQL backends.
    - [playbook] Not create SQL columns `deleted_mailboxes.bytes` and
      `deleted_mailboxes.messages` for OpenLDAP backend.
    - [playbook] Not escape MySQL/MariaDB perserved keywords (`system`) in one SQL command.
    - [playbook] Not enable firewall service after enabled Firewall component.
      Thanks to Dan (daniel.neculai@).
    - Inconsistent DNS query results. Thanks to Dan (daniel.neculai@).
    - Minor web UI tweaks and fixes.

- Updated packages:
    - [Roundcube webmail 1.7.4](https://roundcube.net/news/2026/09/06/security-updates-1.6.19-and-1.7.4),
      addresses 12 security vulnerabilities.
    - [Adminer 6.0.2](https://github.com/vrana/adminer/releases/tag/v6.0.2)
    - Milter v1.8.0
        - New plugin: `throttle`. It replaces the `throttle` plugin of iRedAPD.
    - iRedAPD 6.3

## v1.8.3, Aug 10, 2026 {: #v1.8.3 }

- Improvements:
    - Able to whitelist/blacklist senders of `MAIL FROM:` and header `From:`
      on `SMTP Sessions` page.
    - Able to filter by action "Greylisted" on `SMTP Sessions` page.
    - Show brief greylisting tracking data when it's set to inherit setting.
    - Able to disable pop3/pop3s/imap/imaps services separately
      (`Server Settings` -> `IMAP / POP3 Services`).

- Fixed issues:
    - mlmmj-maintd was ran as `root` user (should be `mlmmj` user).
      Thanks to Мороз Олег Олександрович.
    - Minor web UI tweaks and fixes.

- Updated packages:
    - [Roundcube webmail 1.7.3, addresses 11 security vulnerabilities.](https://roundcube.net/news/2026/08/09/security-updates-1.6.18-and-1.7.3)
    - [Adminer 6.0.0](https://github.com/vrana/adminer/releases/tag/v6.0.0)
    - milter v1.7.1. Fixed issues:
        - Not correctly handle priority of whitelists and blacklists.
        - Not correctly handle catch-all addresses while applying whitelists and
          blacklists.
          Thanks to 247report@.
        - Not correctly handle whitelists/blacklists sent to per-account alias addresses.
          Thanks to Dan (dansenie@).
        - Not handle emails sent to mailing list with additional address extensions.

## v1.8.2, Aug 4, 2026 {: #v1.8.2 }

- Breaking changes:
    - Greylisting is now handled by milter program instead of iRedAPD. The syntax
      of domain and sub-domain names has changed slightly:

          | Type       | Old Format     | New Format      |
          |------------|----------------|-----------------|
          | Domain     | `@domain.com`  | `domain.com`    |
          | Sub-domain | `@.domain.com` | `.domain.com`   |

          Greylisting settings and tracking data will be migrated automatically
          during upgrade. If migration fails, you can run the following command
          to migrate manually:

              cd /opt/iredapd/
              python3 migrate_greylisting_to_milter.py

- Improvements:
    - SQL statements are now compatible with MySQL 8.0.13+. If you're deploying
      with a remote MySQL/MariaDB server, the minimum supported versions are:
      MySQL 8.0.13+, Percona 8.4, or MariaDB 10.2.1.
      Thanks to Jeff (jmproulx@).
    - Notification emails are now always sent to the server admin after
      mailboxes of deleted accounts are removed.
      Thanks to Robert@kuakawa.
    - Added a new configuration option to control whether mail aliases and
      mailing list accounts are displayed in the global or per-domain address
      book of SOGo Groupware.
      Thanks to vlsc@.

- Fixed issues:
    - Roundcube entry point not enabled in Nginx when redeploying or
      re-enabling Roundcube as the default web application of the website
      homepage.
    - Symbolic links not created for Roundcube third-party skins and plugins.
    - Duplicate MariaDB log file entries in logrotate configuration files.
      Thanks to Robert.
    - Unused logrotate config files left behind after OS upgrade not being
      removed.
      Thanks to Robert.
    - DKIM key for the server hostname always reported as mismatched.
      Thanks to Kordian Sawikowski for the report.
    - Minor web UI tweaks and fixes.

- Updated packages:
    - [Adminer v5.5.1](https://github.com/vrana/adminer/releases/tag/v5.5.1)
    - Milter v1.7.0
        - New plugin: `greylisting`. It replaces the `greylisting` plugin of iRedAPD.
        - Fixed issues:
            - Emails sent to mailing lists for subscription (`+subscribe`)
              and unsubscription (`+unsubscribe`), or to owner of mailing list
              (`+owner`) were incorrectly rejected.
            - DKIM signing was not applied for alias domains.
            - Null sender was not handled properly when applying plugins.

## v1.8.1, Jul 15, 2026 {: #v1.8.1 }

- Improvements:
    - Able to whitelist / blacklist sender, recipients and client IP address
      on `SMTP Sessions` page.
    - Disallow domain admin to set mailbox quota size lower than current
      mailbox size.

- Fixed issues:
    - Domain admin cannot view any data on `SMTP Sessions` page.
    - Error while migrating iRedAPD plugins to milter.
    - Error while blacklisting an address on Quarantined Mails page.
      Thanks to Robert and Dheeren Johri.

- Updated packages:
    - adminer 5.4.4
    - milter v1.6.1. Fixed issues:
        - Not recognize global whitelists and blacklists.

- Updated translation:
    - pl_PL (Polski). Thanks to Kordian Sawikowski.

## v1.8.0, Jul 10, 2026 {: #v1.8.0 }

- Breaking changes:
    - Whitelisting and blacklisting are now handled by milter program, syntax of
      domain and sub-domain names are slightly different:
        - Domain: `@domain.com` (old) -> `domain.com` (new)
        - Sub-domain: `@.domain.com` (old) -> `.domain.com` (new)

        All existing blacklists and whitelists will be migrated to milter
        automatically during upgrade. If failed, you can still migrate manually
        with commands below:

            cd /opt/iredapd
            python3 migrate_to_milter.py

- New features:
    - API endpoints for managing DKIM keys.
    - Able to create DKIM key while creating new domain or adding alias domains.
      API parameter `create_dkim_key`, `dkim_key_selector`, `dkim_key_length`.
    - Able to view DNS records of alias domains on domain profile page, under
      `Alias Domains` section.
    - [openldap] Able to manage access policy and moderators of mail alias account.
    - New milter plugins (available on `Server Settings` -> `Milter`):
        - `force_change_password`: used to force users to change password
          periodically. Admin can set the password to never expire on the user
          profile page. Disabled by default. iRedAPD plugin `force_change_password`
          will be disabled.
        - `acl`: used to strictly enforce access policies on mailing lists and
          mail alias accounts. Enabled by default. iRedAPD plugins
          `ldap_maillist_access_policy`, `sql_alias_access_policy`,
          and `sql_ml_access_policy` will be disabled.
        - `wblist`: whitelisting and blacklisting. Based on IP addresses,
          domain names and email addresses. Enabled by default. iRedAPD plugins
          `amavisd_wblist` will be disabled.

- Improvements:
    - Add custom (bash) shell script (`/opt/iredmail/custom/bind/custom.sh`)
      used to customize ISC BIND config file.
    - Send an email to postmaster when failed to remove mailbox of deleted
      account.
    - Display relay info on user list page.
    - Display SQL database names and size on Dashboard page for PostgreSQL backend.
    - [ad] Supports replicating from Samba (Active Directory Domain Controller)
      and OpenLDAP.
    - [ad] More robust and simplified account replication.
    - [ad] Indicate whether groups are replicated on Account Resources list page.

- Fixed issues:
    - Not successfully switch to php module 8.2 on CentOS/Rocky/Alma 8 and 9.
    - Not grant apparmor permission for clamav to scan files under `/var/spool/amavisd/`.
      Thanks to Daniel Neculai.
    - Disabling for SOGo user messed up all SOGo user profiles.
      Thanks to jakumpe@.
    - Not actually remove mailbox of deleted account.
    - [autodiscover] Incorrect xmlns in autodiscover response.
      Thanks to vlsc@.
    - MariaDB doesn't work on Ubuntu 26.04.
    - Not exclude external email addresses while adding per-user alias addresses.
      Thanks to traditionsllc.
    - [ad] Global admin cannot login when it's an AD user.
    - [ad] No per-domain address book in SOGo.
      Thanks to vlsc@.
    - [autodiscover] Return http status code 200 instead of 400 when request is not supported.
      Thanks to vlsc@.
    - [autodiscover] Incorrect xml schema URL in autodiscover XML.
      Thanks to vlsc@.
    - Not display info of both inbound and outbound relay on domain list page.
    - Invalid characters on OTP page.

- Updated packages:
    - milter v1.6.0. Introduces 3 new plugins which replace iRedAPD plugins.
    - [adminer v5.4.3](https://github.com/vrana/adminer/releases/tag/v5.4.3)

- New translations:
    - zh_CN (Traditional Chinese). Thanks to Eric@aoetek.

## v1.7.5, Jul 7, 2026 {: #v1.7.5 }

- Updated package:
    - Roundcube webmail 1.7.2, addressed 6 security vulnerabilities. [Release Notes](https://roundcube.net/news/2026/07/05/security-updates-1.6.17-and-1.7.2)

## v1.7.4, May 25, 2026 {: #v1.7.4 }

- Improvements:
    - Able to delete account on search result page and account profile page.
    - Display header `X-Spam-Status` and its value while viewing quarantined
      mail.
    - Save removed and remained SQL records after cleaned up milter database.
      Numbers will be displayed on Activities page too.
    - Remove `Unsubscribe ALL subscribers` option to prevent accidental operation.
      Thanks to Brian.
    - Update packages to latest version if available when upgrading EE.
    - Protect web-based installation with http basic auth.
    - Amavisd is now called as a milter (via `amavisd-milter`). We don't call
      it with Postfix parameter `content_filter` anymore.

- Fixed issues:
    - Not generate apparmor config file for php-fpm on Ubuntu.
    - Incorrectly ce-create DKIM key when using non-default dkim selector.
      Thanks to Davesworld@forum.
    - Blacklist sender email address instead of sender domain by default.
      Thanks to dansenie.
    - Cannot view full headers of quarantined emails in some case.
      Thanks to dansenie.

- Updated packages:
    - [SOGo Groupware v5.12.8](https://www.sogo.nu/news/2026/sogo-v5128-released.html).
      Addressed 4 security vulnerabilities.
    - Roundcube webmail 1.7.1, addressed 8 security vulnerabilities. Release notes: [v1.7.0](https://roundcube.net/news/2026/05/10/roundcube-1.7.0-released), [v1.7.1](https://roundcube.net/news/2026/05/24/security-updates-1.6.16-and-1.7.1).

        Roundcube 1.7.0 drops support for PHP<8.1, hence PHP packages on
        CentOS / Rocky / AlmaLinux 8 and 9 will be upgraded to version 8.2
        automatically (via command
        `dnf module enable -y php:8.2 && dnf module switch-to -y php:8.2`).

    - milter v1.5.1. Update dependent packages and rebuild with Golang v1.26.3
      (includes security fixes).

## v1.7.3, May 08, 2026 {: #v1.7.3 }

- Built with Golang v1.26.3 which addresses security vulnerabilities in several standard packages. <https://go.dev/doc/devel/release#go1.26.3>
- Removed OpenBSD support due to no one run EE on it.
- Drop push notification support and disable doveadm http api. It didn't work
  due to a [Dovecot "bug"](https://dovecot.org/mailman3/archives/list/dovecot@dovecot.org/thread/M7ZICN7IXLMF6IRHVNP7PAQZSAWI6GW4/).
- Fixed issues:
    - [dovecot] Not disable quota-status service when using NFS storage. FYI ["Do not use the quota-status service (with NFS)."](https://doc.dovecot.org/2.3/configuration_manual/nfs/)
    - [dovecot] Add missing email headers in quota warning notification email.
    - [dovecot] Not send quota warning to end user and postmaster.
      Thanks to v.gritsch.
    - [dovecot] Cron job `doveadm fts optimize -A` generates file with incorrect
      file owner (`root`), which causes error `Failed to open glass revision
      file for reading`.
    - [mlmmj] Not actually sync mailing list subscribers from disk to SQL db.
    - [ad] User cannot login for self service.
      Thanks to v.gritsch.
    - [ad] Cannot update user filter and group filter.
      Thanks to Serhii Zahuba.
    - [ad] Not sync group members after initial replication.
      Thanks to Serhii Zahuba.
    - Not send quarantine notifications.
    - Minor web UI tweaks and fixes.

## v1.7.2, April 10, 2026 {: #v1.7.2 }

- Built with Golang v1.26.2 which addresses security vulnerabilities in
  several standard packages. <https://go.dev/doc/devel/release#go1.26.2>
- Improvements:
    - Display additional warning message if a later version contains security
      fixes.
    - Able to set selector and key length while creating DKIM key.
    - [firewall] Able to add firewall rule with network port range (e.g. 1000-1005).
    - [fail2ban] Replace action `iptables-multiport` by `firewallcmd-multiport`
      on RedHat family OSes.
    - [ad] Support renaming email address.
    - [ad] Log all added/updated/removed accounts.
    - [ad] Mention Bind DN requires domain admin privilege to query deleted
      accounts for removing deleted account locally.
    - Allow domain admin to create and delete DKIM keys.
- Fixed issues:
    - Not show all email headers while viewing full header of quarantined email.
    - [postfix] Incorrect SQL lookup file for virtual mailboxes.
      Thanks to TUCAN IT.
    - [ad] Account was not removed locally after removed from Active Directory.
      Thanks to Serhii Zahuba.
    - [dovecot] Not enable quota-status service for Dovecot 2.4 (Debian 13).
    - [dovecot] Missing quota_status_* parameters for Dovecot 2.4 (Debian 13).
      Thanks to TUCAN IT.

## v1.7.1, Mar 30, 2026 {: #v1.7.1 }

- Improvements:
    - Able to update DKIM selector.
- Fixed issues:
    - Not stop mlmmjadmin service before removing its systemd service file.
      Thanks to Fabian Santiago.
    - Domain admin cannot manage mailing list subscribers.
    - Setting access policy for mailing list may fail.
    - [dovecot] Incorrect quota usage info on user profile page.
      Thanks to Serhii Zahuba.
- Updated packages:
    - [Roundcube webmail 1.6.15 (security fix)](https://github.com/roundcube/roundcubemail/releases/tag/1.6.15)

## v1.7.0, Mar 26, 2026 {: #v1.7.0 }

- Supports new distribution release:
    - Ubuntu 26.04 LTS (tested with nightly build, will re-test with stable
      release later)
- Removed component `mlmmjadmin`, all features have been implemented in EE
  internally.
    - EE will migrate data of existing (mlmmj) mailing list accounts at the end
      of EE upgrade automatically.
    - Mailing list settings are stored in SQL table `vmail.maillist_settings`.
    - Subscribers are stored in `vmail.maillist_subscribers`.
    - Mailing list may have a lot subscribers, adding many subscribers in
      LDAP or removing many from LDAP could take long time (e.g. 10 seconds,
      or even minutes), so we decide to store subscribers in SQL db too for
      OpenLDAP backend.
- Improvements:
    - Able to sort by Display Name on mailing list and mail alias list page.
    - Able to sort by Employee ID on user list page.
    - [fail2ban] No more delay while unbanning IP address(es).
    - Smoothly switch to new URI of admin panel (default is `/admin/`).
    - Able to archive mailing list data while deleting domain.
    - If no access policy is given while creating mail alias account, it will
      be set to "moderators only" by default.
    - [ldap] Display full dn while viewing LDIF data of account.
    - Display quota usage on user profile page.
    - Do not send quarantine notification to end user if domain doesn't enable
      self service. Thanks to Espen.
    - Re-enable Dovecot quota status service (was disabled in v1.5.0).
- Fixed issues:
    - [postfix] DKIM signature may be broken due to mime conversion handled by
      Postfix internally.
    - [nginx] Not block access to `composer.lock` under Roundcube root directory.
    - [ldap] Cannot filter accounts based on first char of email address.
    - [self-service] End user cannot see all received mails.
      Thanks to Lance Reynolds.
    - [self-service] Pagination doesn't work on Sent Mails / Received Mails pages.
      Thanks to Lance Reynolds.
    - [dovecot] Mailbox current quota usage didn't work on Debian 13 (trixie).
      Thanks to pamartin64@forum.
    - [dovecot] Mailbox quota limit didn't work on Debian 13 (trixie).
      Thanks to pamartin64@forum.
    - [nginx] Incorrect XML tag in autoconfig xml file.
    - ACL for admin panel (`/admin/` by default) was (incorrectly) applied for
      self-service endpoint (`/self-service/` by default).
    - Per-domain password policy was not enforced while resetting password.
      Thanks to Leon Koster.
    - Pagination doesn't work on Activities page.
    - Minor web UI tweaks.
- Updated packages:
    - [Roundcube webmail 1.6.14 (security fixes)](https://github.com/roundcube/roundcubemail/releases/tag/1.6.14)
    - milter v1.5.0.
        - fixed: Not correctly handle SMTP session which sends multiple emails in same session.

## v1.6.2, Feb 9, 2026 {: #v1.6.2 }

- Updated packages:
    - [Roundcube 1.6.13, addresses security issues.](https://github.com/roundcube/roundcubemail/releases/tag/1.6.13).
    - [Adminer 5.4.2, addresses security issues.](https://github.com/vrana/adminer/releases/tag/v5.4.2)

## v1.6.1, Jan 16, 2026 {: #v1.6.1 }

- API changes:
    - Query parameter `jails` has been removed for below 2 URIs, introduces 3
      new parameters: `jail`, `ip`, `country`.
        - `GET /api/f2b/banned`
        - `DELETE /api/f2b/unban_all`
- New features:
    - Able to set global relay host and login username/password
      (`Server Settings` -> `SMTP Service`).
    - Able to set access control for 3 web applications (`Server Settings` ->
      `Web Applications`): EE, Adminer, Netdata. If you have custom access
      controls in config files under `/opt/iredmail/custom/nginx/webapps/`,
      better remove the custom ones and manage them on EE web UI instead.
- Improvements:
    - Refacter deployment code base with grpc.
    - Abort to sort banned IP addresses by IP, country, hostname, jail, time stamp.
    - Able to filter banned IP addresses by IP, country, jail.
    - Add link on `Banned IP Addresses` page, jump to manage whitelisted
      Fail2ban clients (`Server Settings` -> `Fail2ban`).
- Fixed issues:
    - Unable to create new DKIM key after removed catch-all key.
      Thanks to Monel.
    - Prosody daemon cannot read ssl cert/key files.
      Thanks to Brian D. Lisle.
    - Incorrect file permission of logrotate config files (/etc/logrotate.d/*).
      Thanks to Pam.
    - Incorrect link to (mlmmj) mailing list profile page in `Top Recipients`
      section on `Dashboard` page,
    - Incorrect sample settings for local delivery agent on domain profile page.
- Updated packages:
    - iRedAPD 6.1
    - mlmmjadmin 3.6.2

## v1.6.0, Dec 29, 2025 {: #v1.6.0 }

- Supports new distribution release:
    - OpenBSD 7.8. Support for 7.6 will be dropped in 6 months.
- Z-Push is now disabled on RedHat family OSes and Debian 13 (trixie) due
  to missing required php-imap package.
- Last login tracking is now disabled on RedHat family OSes release 9 for
  PostgreSQL backend, due to buggy Dovecot-2.3.16.
- New features:
    - Replicate users and groups from Microsoft Active Directory to iRedMail
      server as mail users and mail aliases. Click "Account Resources" on left
      sidebar to add such replication. [Tutorial](./ee.ad.html)
    - Supports using a remote MySQL or MariaDB server as backend to store
      mail accounts and application data. [Tutorial](./ee.remote.mysql.html)
- Improvements:
    - Remove data from Z-Push database while removing user or domain.
    - Sign mobileconfig file with ssl cert (requested with the builtin SSL
      cert manager).
    - Display custom short branding name as issuer in 2FA authorizator app.
    - Do not require email address in http query for Mozilla autoconfig.
    - Able to filter activities by admin, account, client IP and event name.
- Fixed issues:
    - Incorrect sieve config on Debian 13 (trixie).
    - Incorrect setting in Apple mobileconfig file for SMTP connection.
      Thanks to Samet Yilmaz.
    - Not update email address after renamed user in Roundcube SQL table
      `identities`.
      Thanks to noc@.
    - Domain admin cannot search accounts under managed domains.
      Thanks to Leon Koster.
    - Duplicate UUID in generated mobileconfig file.
      Thanks to dmytro.storozhuk@.
    - Not set correct account priority for throttle settings.
      Thanks to noc@.
    - Fail to re-issue ssl cert after added new domain name in cert.
    - Not update zpush config file to disable caldav/carddav service after
      removed SOGo component.
      Thanks to Daniel Neculai.
    - Not correctly apply default quota for new user.
      Thanks to Daniel Neculai.
    - Not apply default timezone for new user.
      Thanks to Daniel Neculai.
    - Incorrect comment lines of sample relay settings on user profile page.
      Thanks to Daniel Neculai.
    - Not remove commands `/usr/local/bin/z-push-*` while uninstall Z-Push
      component.
      Thanks to Daniel Neculai.
    - Several incorrect parameter value types in API doc.
    - Few minor web UI issues.
- Updated packages:
    - roundcube 1.6.12 ([fixes 2 security vulnerabilities](https://roundcube.net/news/2025/12/13/security-updates-1.6.12-and-1.5.12))
    - milter v1.4.0
        - Not correctly mark message as received for local recipients.
        - Fixed: Not reject email with invalid address in `From:` header.
        - Fixed: Not reject email which not contain `From:` header.
    - iRedAPD 6.0, supports secure (ssl) sql connection.
    - mlmmjadmin 3.6.0, supports secure (ssl) sql connection.

## v1.5.1, Sep 29, 2025 {: #v1.5.1 }

- API:
    - NEW: Export mailbox quota usage while getting full user profile
      (`GET /api/user/<email>`):
    - __BREAKING CHANGE__: last login date has been moved to same level of user profile:

```
# GET /api/user/<email>
{
    "_msg": ...,
    "_success": ...,
    "data": {
        "profile": {
            ...
            "last_login": {...}         // OLD. REMOVED.
        },
        "last_login": {...},            // NEW
        "used_quota": {                 // NEW
            "size": ...,                // Size (in bytes) of stored messages
            "messages": ...             // Number of stored messages
        }
    }
}
```

- Improvements:
    - Remove data in SpamAssassin SQL database while removing user or domain.
    - Update SQL databases used by other applications while renaming user's
      email address.
    - Able to abort disabling component.
    - Always allow deleting SQL database and user while disabling component.
    - PostgreSQL now loads additional config files under `/opt/iredmail/custom/postgresql/conf.d/`.
    - Able to check all search result with the new `Previous Page` and `Next
      Page` buttons.
    - Display password last change date on user list and profile page.
    - Allow to customize base URI of SOGo Groupware. Defaults to `/SOGo/`.
      Note: SOGo hard-codes this URI internally, it will be redirected to
      `/SOGo/` after login.

- Fixed issues:
    - Email sent by mlmmj was not signed with DKIM signature. Thanks to Peter.
    - Incorrect URLs of newsletter subscription and unsubscription.
    - Resetting password always reports error INVALID_LINK.
      Thanks to Leon Koster.
    - Not correctly create symbol link of Roundcube third-party plugins.
    - Not save password last change time in UTC timezone in Roundcube.
    - Not backup milter SQL database (introduced in EE v1.5.0).
    - Incorrect path to mysql client on RedHat family OS version 8.
    - Upgrade from EE v1.3.0 failed due to missing milter related file
      introduced in v1.4.0.
    - Cannot start netdata in Docker container.
    - Mistakenly hard-coded hostname in DNS result page. Thanks to Ian Little.
    - Missing python module on Rocky 8. Thanks to Justin.
    - Incorrect permission on PostgreSQL data directory. Thanks to Swarn Sandhu.

- Updated packages:
    - milter v1.2.0
        - Fixed: Not correctly count sent / received mails.
        - Fixed: Not correctly recognize emails sent with `sendmail` or `mail`
          commands from localhost.
    - adminer 5.4.1

## v1.5.0, Sep 8, 2025 {: #v1.5.0 }

> __BREAKING CHANGES__
>
> - Dovecot quota status service has been removed. If you have custom Postfix
>   config file `/opt/iredmail/custom/postfix/main.cf`, please remove line
>   `check_policy_service inet:127.0.0.1:12340` and restart Postfix service.
>       - It's not recommended to maintain custom Postfix settings with
>         `/opt/iredmail/custom/postfix/main.cf` and `/opt/iredmail/custom/postfix/master.cf`.
>         Read our [`Best Practice`](./ee.best.practice.html#postfix) tutorial
>         for customization.

- Supports new distribution release:
    - Debian 13.
        - __WARNING__: Debian 13 offers Dovecot 2.4 which uses different config
          syntax than Dovecot 2.3. If you have custom config files for Dovecot
          2.3, Dovecot may fail to start. In this case, you must fix config
          syntax manually in your custom config files.
        - __WARNING__: SOGo team doesn't offer binary packages for Debian 13 yet,
          so if you're running SOGo on Debian, do __NOT__ upgrade OS right now.
        - Driver of full-text search has been switched from `fts-xapian`
          (third-party driver) to `fts-flatcurve` (Dovecot builtin driver).
            - Dovecot will re-index all mails after upgraded to Debian 13 when
              user accesses the mailbox.
            - You may want to remove directory `xapian-indexes` inside each
              mailbox manually, it stores index data generated by `fts-xapian`,
              it's useless after switched to `fts-flatcurve`, and it may
              take a lot disk space.

- Docker edition is now available, based on Debian 12 and Ubuntu 24.04,
  available for amd64 and arm64 platform:
  <https://hub.docker.com/r/iredmail/ee>

- New features:
    - Able to view / manage smtp sessions saved by milter. Old sessions will
      be cleaned up everyday. Defaults to keep for 30 days.
    - Able to discard saved changes of server settings.
    - While disabling a component, you can now choose to uninstall software,
      remove its config files and data, SQL database and SQL user.

- Improvements:
    - Sort mail users by display name.
    - Install netdata from yum/apt repositories offered by upstream (netdata).
      __WARNING__: Directory `/opt/netdata/` will be removed automatically.
    - Show commands used to query DNS records manually.
    - Able to manage per-user mailbox path on user profile page.
    - Disabled Dovecot quota status service (not much useful but takes up dict
      processes).
    - Set `vsz_limit=0` (unlimited) in Dovecot by default.
    - Able to download quarantined mail.
    - Able to release or delete multiple quarantined mails.
    - Able to release or delete quarantined mail while adding whitelist or
      blacklist.
    - Disabled DKIM verification for sent emails in Amavisd.
    - Show allowed special characters while updating Password Policy.

- Fixed issues:
    - Data was not loaded on Sent Mails and Received Mails pages.
    - Email sent by mlmmj was not signed with DKIM signature.
    - Not generate mailbox path if mailbox format is not "maildir".
    - Cannot add firewall rule in some cases.
    - Not reload Prosody service after successfully requested or renewed ssl cert.
    - DKIM verification failed due to Amavisd inserts disclaimer text after
      milter signs DKIM signature. Disclaimer is disabled by default now.

- Updated packages:
    - adminer v5.4.0
    - mlmmjadmin 3.5.0
    - Z-Push v2.7.6 (security fix)
    - milter v1.1.0

- New translations:
    - pl_PL (Polski). Thanks to Kordian Sawikowski.
    - fr_FR (Français). Thanks to Monel Dossou.

## v1.4.0, Jul 11, 2025 {: #v1.4.0 }

- New milter program.
    - Currently only one plugin (`dkim`) is available.
    - Plugin `dkim`: signing DKIM key on outbound messages. It stores DKIM
      keys in SQL table `vmail.dkim`, admins can generate per-domain
      key on EE web UI (the DNS modal window).
    - Existing DKIM keys used by Amavisd will be migrated to SQL table
      `vmail.dkim` automatically during upgrade.
    - Admins can manage milter plugins on web UI (`Server Settings` -> `Milter`).

- New features:
    - Export managed domains and accounts (in Excel file format `.xlsx`).

- Improvements:
    - More spam policy options (bypass, quarantine, discard).
    - Improved layout of quarantined notification email.
    - [LDAP] Disallow changing LDAP suffix.
    - [LDAP] Add a checkbox to enable / disable mail forwarding on user profile
      page.
    - Add labels on user list page to indicate user has forwarding addresses
      and member of certain mailing lists.
    - Simplify error message of DNS query result.
    - New option to keep software up to date during deployment.
    - Simplify deployment modal window.
    - EE now logs to `/var/log/iredmail/` instead of `/opt/iredmail/log/`.

- Fixed issues:
    - autoconfig and autodiscover didn't work in some cases.
      Thanks Lance for the report.
    - [LDAP] Not set password last change date for postmaster@ user.
    - [LDAP] Not convert ldap suffix to lower cases.
      Thanks Michael for the feedback.
    - Display `weight` attribute in autoconfig and autodiscover DNS record.
    - Not display user last login date while filtering by first character
      of email address on user list page.
      Thanks Robert for the feedback.
    - Server uptime was not updated on Dashboard page.
      Thanks Robert for the feedback.
    - Not preserve Fail2ban whitelists while migrating from iRedMail Easy.
      Thanks Robert for the feedback.
    - User cannot login due to not removing deprecated sql columns in
      `vmail.mailbox`.
    - Fix endless loop while cleaning up deleted mailboxes.
    - Not correctly enable IPv6 support in Postfix and Nginx.

- Updated packages:
    - netdata v2.5.4

- New translation: th_TH (Thai).
  Thanks to Anucha <achn.syps _at_ gmail.com>.

## v1.3.1, Jun 3, 2025 {: #v1.3.1 }

- Fixed issues:
    - [PostgreSQL] Not set `NOT NULL` for SQL table `vmail.mailbox.employeeid`.
    - Not remove Nginx config snippet files after disabled SOGo.
    - Not properly expire cache of static files (js/css).
    - Not generate file `/opt/iredmail/ssl/cert.pem` after successfully
      requested ssl cert from Let's Encrypt.
    - Not handle error if SOGo user profile is empty.
    - Not upgrade required components while after upgraded EE binary.

- Updated packages:
    - roundcube 1.6.11 (security fix)
    - netdata v2.5.2
    - iRedAPD 5.9.1

## v1.3.0, May 22, 2025 {: #v1.3.0 }

- Supports new distribution releases:
    - OpenBSD 7.7. Drops 7.5.
    - CentOS Stream 10. Note: SOGo Groupware is not available on CentOS 10 yet.

- New features:
    - [SSL certificate management](./ee.cert.html): Request free cert from Let's Encrypt with
      multiple domain names support, renew the cert automatically.
    - View all DNS records of an email domain. Click the "DNS" badge on domain
      list page, or domain profile page.

- Improvements:
    - Show a modal window to select ActiveSync server when enabling or
      disabling SOGo and Z-Push component.
    - Store Z-Push state in SQL db instead of plain files.
    - Rotate Z-Push log file daily and keep for 90 copies (was weekly and 20 copies).
    - Log enabled / disabled components.
    - Able to delete all whitelists or blacklists.
    - Display disk usage on Dashboard page.
    - Always display login username on left sidebar.
    - Cache static files (image / css / js files) for one day by default.
    - Report error if custom locale (JSON) file has invalid format.

- Fixed issues:
    - Not set `Reply-To:` to mailing list address by default.
    - Generate content in wrong format in `/etc/postfix/sasl_passwords`.
      Thanks Fabian Santiago for the report.
    - Not enable IPv6 support in Postfix, Dovecot and Nginx.
      Thanks Fabian Santiago for the report.
    - MariaDB may have improper row format on server upgraded from old OS release.
    - [Amavisd] Do not quarantine detected spam by default.
      If admin chooses to not quarantine detected spams, the setting in Amavisd
      config file will overrides admin's spam policy stored in SQL db, which
      causes improper result.
      Thanks Fabian Santiago for the report.
    - Query parameter `limit` was ignored in several API endpoints.
    - Not correctly activate Z-Push as activesync server.
      Thanks Fabian Santiago for the report.
    - [self-service] Cannot whitelist sender on Quarantined Mails page.
      Thanks Fabian Santiago for the report.
    - Not redirect to correct URL while subscribing to or unsubscribing from
      newsletter.
    - [OpenLDAP] Not correctly update allocated quota size on domain list page.
    - Whitelisted IPs are not written into Fail2ban config file.
    - Not use correct password algorithm for OpenLDAP backend on RHEL-family OS.
      Thanks Laurent DUPIRE for the report.
    - Standalone admin was not recognized as global admin.
      Thanks Stéphane for the feedback.
    - Updating user and admin profiles with invalid password returns unexpected error.

- Updated translations:
    - de_DE (German). Thanks to Jochen Häberle <jh _at_ networkerz.de>.

- Updated packages:
    - adminer v5.3.0
    - netdata v2.5.1
    - mlmmjadmin v3.4.0


## v1.2.1, Apr 4, 2025 {: #v1.2.1 }

- Fixed issues:
    - [SQL backends] Not apply required SQL changes to `vmail.mailbox` table.

## v1.2.0, Apr 2, 2025 {: #v1.2.0 }

- Breaking changes:
    - Storing IMAP metadata in file inside mailboxes instead of SQL database.

        If you have shared folders, or enabled http push notification, you
        have to reset ACL or re-enable http push notification.

- New features:
    - [Z-Push](https://z-push.org) is now available as alternative ActiveSync server.
        - Fail2ban integration for activesync auth failure is enabled by default.
    - __Password recovery__. Allow end user to reset password with a recovery email. Notes:
        - User must login to self-service and add recovery email first, so
          that user can reset password with this recovery email.
        - A SMTP Account is required to send emails while user requests to
          reset password.

- Improvements:
    - [web] Add links to view per-domain, per-user mail activities.
    - [web] Able to disable creating IMAP folder for email address extension.
      When local user `user@domain.com` receives an email sent to
      `user+ExT@domain.com`, do not create mailbox folder `ExT` and deliver
      email to the folder.
    - [web] Able to re-deploy backend database (MariaDB, PostgreSQL, OpenLDAP0.
    - [server] Discard duplicate emails by default in global sieve rule.
    - [server] Supports storing custom Postfix config snippets in
      `/opt/iredmail/custom/postfix/append_main.cf` and `append_master.cf`.
      Full content of these 2 files will be appended to the end of
      `/etc/postfix/main.cf` and `master.cf`.
    - [Fail2ban] Monitoring EE log file for login failures.
    - [SOGo] Re-create SQL VIEW to display more contact info stored in
      newly added SQL columns in `vmail.mailbox`.
    - [SQL backends] Able to manage more info of a mail user: first name, last
      name, mobile numbers, telphone numbers, birthday.

- Fixed issues:
    - [web] Updating `Server Settings` may lose some other settings.
    - [web] Cannot re-upload custom logo image.
    - [web] Typing 2FA security code doesn't work well with numeric keypad.
    - [server] Incorrect firewall rules in some cases.
    - [server] Incorrect sql column in SQL VIEW `sogo.users`.
    - [server] Storing IMAP metadata in SQL is not working well, fallback to
      store in file inside user mailbox instead.
    - [server] Not sync mail attachment size with web upload file size.
    - [server] Incorrect SQL column definitions in table `amavisd.msgs`.
    - [server] Error while setting owner/permission of a lot DKIM keys.
      Thanks subarticThrone@forum for the feedback.

- Updated translations:
    - de_DE (German). Thanks to Jochen Häberle <jh _at_ networkerz.de>.

- Updated packages:
    - adminer v5.1.1
    - iRedAPD 5.9.0
    - netdata 2.3.2

## v1.1.0, Mar 11, 2025 {: #v1.1.0 }

- API:
    - Parameter name changed:
        - User profile (`/api/user/{email}`): `employeeid` -> `employee_id`.
    - URI changed:
        - Release quarantined mails: `/api/activities/msg/{mail_id}` ->
          `/api/activities/msg/{mail_id}`.

- New features:
    - Self service. End users can login to EE to manage personal information,
      whitelists / blacklists, spam policy and more. Defaults to URL
      `https://<your-server>/self-service/`.

- Improvements:
    - Amavisd: Create symbol link `/etc/amavisd.conf` on RHEL-family.
    - netdata: Avoid the login page and splash screen, also disable cloud.

- Fixed issues:
    - [web] Failed in adding whitelisting or blacklisting addresses with leading
      or ending whitespace.
    - [web] Last Logins page may contain non-existing users.
    - [server] Missing required Dovecot (sub-)package on Debian/Ubuntu. fixes #1153
    - [server] Dovecot: Not eanble stats-writer. fixes #1154
    - [server] SOGo: Add missing GroupObjectClasses for OpenLDAP backend. fixes #1155
    - [server] netdata cannot load cloud config '/opt/netdata/var/lib/netdata/cloud.d/cloud.conf'.

- Updated packages:
    - Adminer v5.0.2
    - netdata v2.2.6

## v1.0.2, Feb 20, 2025 {: #v1.0.2 }

- New features:
    - You can now customize branding on web UI directly (Server Settings ->
      Custom Branding), including short and full brand name, website link,
      logo image and favicon icon.

- Improvements:
    - [web] Able to enable LDAP over TLS and SSL.
    - [web] Able to display more accounts on user list page. Defaults to 50.
    - [web] On user list page, it's now able to sort by quota usage pacentage
      or stored size.
    - [web] On `Last Logins` page, it's now able to sort by either IMAP, POP3
      or delivery.
    - Improve performance while deleting multiple mailboxes at the same time.
    - dovecot: Switch to old stats plugin so that netdata can collect metrics.
    - netdata: Switch all Python plugins to Go for better performance.

- Fixed:
    - [web] Not preserve address extension in forwarding address.
      Thanks Jean-lou Schmidt for the feedback.
    - [web] Filter of disabled domains is incorrect.
    - [web] Normal admin was able to update domain quota and account limits.
    - [web] Cannot save max retries and timeout while updating Push Notification
      settings.
    - [server] Amavisd cannot save mail subject longer than 255 characters.
    - [server] Amavisd requires at least 2 child processes (was set to 1).
    - [server] Netdata doesn't collect data for OpenLDAP server.
    - Migrating from non-EE server may take too much time to update existing
      Amavisd SQL tables.
    - Succeeded deployment may be displayed as Aborted in some case.

- Updated packages:
    - mlmmjadmin 3.3.1
    - netdata 2.2.5
    - roundcube 1.6.10

## v1.0.1, Jan 26, 2025 {: #v1.0.1 }

- Improvements:
    - [web] Able to allow users to add auxiliary IMAP accounts
      (`SOGoMailAuxiliaryUserAccountsEnabled=YES`).

- Fixed:
    - [web] Cannot save some checkbox status on `Server Settings` page.

## v1.0.0, Jan 24, 2025 {: #v1.0.0 }

- New features:
    - HTTP Push notification. Send basic info of newly received email message
      to your http endpoint. Note: it does not send full mail headers or body.
      FYI <https://doc.dovecot.org/main/core/plugins/push_notification.html>
    - Enable doveadm http api. FYI
      <https://doc.dovecot.org/main/core/admin/doveadm.html>

- Improvements:
    - [LDAP backend] Able to add and manage (old-style) mailing list account.
    - Able to accept connections from certain source address to any port
      while adding new firewall rule.
      Thanks Ian for the feedback.
    - Supports autoconfig, autodiscover and mobileconfig out of box. Component
      `Autoconfig and Autodiscover` has been removed.
    - [web] Able to filter events on Activities page.
    - [web] Able to redirect to mail alias profile page from user profile page,
      Membership tab.

- Fixed:
    - [server] Not serve ACME challenge over HTTP directly.
      Let's Encrypt cert renewal may fail with error `Connection refused` if
      the HTTP request is redirected to HTTPS.
    - [server] Incorrectly prefix `[Spam]` text in mail subject when option
      `Always insert X-Spam-* headers` is enabled.
    - [server] Not apply default firewall rules while upgrading from v1.0-beta8
      when Firewall component is enabled.
      Thanks Ian for the report.
    - [server] Not install required package for FTS on Ubuntu 24.04.
    - [server] Disable slow query log in mariadb to prevent large log file. 
      Thanks Günther Pfannhauser for the report.
    - [server] Upgrading from v1.0-beta7 or earlier releases fails.
    - [server] Not restart cron job to load newly added tasks.
    - [api] Cannot reset user password with a hashed password.
      Thanks Michael Stamouli for the report.
    - [api] Cannot use "-" (dash) in password.
    - [web] `Statistics` on Dashboard does not reflect the log retention days.
    - [web] `Delete All` button doesn't work on `Sent Mails` page.
      Thanks Justin for the report.
    - [web] OTP doesn't work. (#1037)
      Thanks Sascha Linke for the report.
    - [web] Several web UI minor fixes and tweaks.

- Updated packages:
    - netdata 2.2.0

## v1.0-beta9, Dec 12, 2024 {: #v1.0-beta9 }

- Dropped distribution releases:
    - Debian 10 (buster). Debian 12 is recommended.
    - Ubuntu 18.04 (bionic). Ubuntu 24.04 LTS is recommended.

- New translation: de_DE (German).
  Thanks to Leslie León Sinclair (leslie84 _at_ nauta.cu).

- New features:
    - Full OpenLDAP backend support.
    - [web] Manage firewall rules on web UI.
    - [web] Manage default MTA transport.
    - [web] Email archiving software integration. Currently only Spider Email
      Archiver <https://spiderd.io> is supported. Spider is developed by
      iRedMail team.
    - [server] Add cron job to remove mailboxes from disk after account was
      deleted.

- Improvements:
    - [server] Set SOGoDisableOrganizerEventCheck=YES in SOGo by default.
    - [server] SOGo Groupware is now available on arm64 platform.
    - [server] Increase Amavisd log line length to 2048 characters.
    - [server] Improve SQL performance by extending `amavisd.msgs` table.
    - [server] Block `.F`, `.melt`, `.fcat`, `.zoo` file extensions by default
      in Amavisd due to no decode program available.
    - [web] Able to filter mail alias and mailing lists accounts by first
      char of email address.
    - [web] Display banner on all pages when new version is available for upgrade.
    - [migration] Migrating from iRedMail Easy is even easier now.

- Fixed issues:
    - [server] Not correctly save spam policy.
    - [server] Do not set default mailbox quota in Dovecot config file.
    - [server] SSL cert/key files have loose file permission. Set to 0400 now.
    - [server] Not update iRedAPD config file to whitelist trusted clients.
      Thanks to Peter Radig for the feedback.
    - [server] Not correctly enable / disable per-domain greylisting service.
    - [server] Not preserve display name and managed domains while renaming mail user.
    - [api] Incorrect parameter value types while creating domain.

- Updated packages:
    - mlmmjadmin 3.3.0
    - netdata 2.0.3
    - iRedAPD 5.8.1
    - uwsgi 2.0.28 (OpenBSD only)

## v1.0-beta8, Sep 14, 2024 {: #v1.0-beta8 }

> We're working hard to finish OpenLDAP support in next beta release, v1.0-beta9.

- [NEW] Able to manage global, per-domain and per-user whitelists and
  blacklists on web UI or API interface.
- [NEW] __Two-factor authentication (2FA)__ with TOTP.
    - [web] Global admin can enforce all domain admins to enable 2FA.
- [NEW] New translation: es_ES (Español). Thanks to Leslie León Sinclair [leslie84 _at_ nauta _dot_ cub].
- Improvements:
    - [api] New parameter `maildir` used to customize mailbox path while
      creating new user or updating user profile.
    - [api][web] Optional: Remove data from other applications while removing
      mailbox or domain. Defaults to keep the data.
    - [api][web] No more max password length.
    - [web] Able to disable 2FA for SOGo user.
    - [web] Able to download deployment log.
    - [web] 2 new cards on Dashboard page: `Top Senders`, `Top Recipients`.
    - [web] Display 3 cards on top of domain profile page: `Statistics of
      latest 24 hours`, `Top Senders`, `Top Recipients`.
    - [web] Able to configure the notification of quarantined emails:
      `Quarantined Mails` -> `Quarantine Notify` (the small bell icon).
    - [web] Able to abort the running deployment.
    - [web] Able to subscribe to or unsubscribe from newsletter-style
      mailing list on web UI.
    - [web] Removed all optional settings in setup wizard. Please tune the
      server after initial deployment.
    - [web] Component `Firewall` is disabled during initial setup.
      Setup will restart firewall at the end of deployment, it blocks the
      network port used by setup and causes deployment failure. Feel free
      to enable it after initial setup.
    - [web] Able to filter user accounts by first character of email address.
    - [web] Able to filter disabled user accounts.
    - [server] Disable SpamAssassin rule `RCVD_IN_DNSWL_HI` (Sender listed at
      http://www.dnswl.org/ with high trust) due to too many false positives.
- Fixed issues:
    - [server] Not correctly wrap IPv6 addresses (saved in `Server Settings` ->
      `Trusted Clients`) in Postfix config file.
      Thanks to Peter Radig for the feedback.
    - [server] ClamAV can not scan emails due to permission issue.
      Thanks to Peter Radig for the feedback.
    - [api] Normal domain admin may be able to delete any domain via API calls.
    - [web] Incorrect count while displaying disabled domains.
    - Rotated log files (/opt/iredmail/log/*.log) were not compressed.
- Updated packages:
    - Roundcube 1.6.9, 1.5.9
    - netdata v1.47.1
    - Fail2ban 1.1.0 (OpenBSD only)
    - Adminer has been replaced by AdminerEvo and upgraded to v4.8.4.
      Original Adminer project was abandoned, AdminerEvo is the successor.
      https://github.com/adminerevo/adminerevo
- Known issues:
    - Fail2ban cannot start on OpenBSD after system reboot.

## v1.0-beta7, Aug 2, 2024 {: #v1.0-beta7 }

- [NEW] Full documentation of the RESTful API interface is now embedded and
  accessible by clicking `API Doc` link on page foot after logged in as global
  admin. It's also accessible online: https://www.iredmail.org/ee/api/index.html.
- [NEW] Amavisd integration:
    - View basic info of incoming and outgoing emails.
    - Manage global, per-domain and per-user spam policy.
    - View, release, delete quarantined emails.
    - Add sender or recipient to whitelist or blacklist on different mail list pages.
    - Show statistics of latest 24 hours on Dashboard page.

- Improvements:
    - [server] User password is forced to be at least 8 characters for security concern.
    - [server] Add 5 new columns in SQL table `amavisd.msgs` to simplify SQL
      queries and better performance: `sender_domain`, `sender_mail`, `rid`,
      `rcpt_domain`, `rcpt_mail`.
    - [server] FTS is now available on CentOS / Rocky / AlmaLinux 9.
      Defaults to disabled.
    - [server] Track user last login date:
        - Store user last login time in PostgreSQL backend on Debian 12,
          Ubuntu 22.04 and 24.04, CentOS / Rocky / AlmaLinux 9, OpenBSD 7.3 and later.
          Note: MariaDB / OpenLDAP backends already have this feature.
        - It's now enabled all backends by default if it's supported by Dovecot.
    - [web] Remove duplicate Enable / Disable options in user / list / alias
      account list page.
    - [web] Able to enable / disable account on mailing list and mail alias list
      pages by clicking the account status icon.
    - [web] Many minor UI improvements.

- Fixed issues:
    - [playbook] Postfix config is messed and not enable SMTP smuggling fix.
      Thanks to Ian for the feedback.
    - [web] Cannot update user's employee ID.
    - [web] Cannot view mail alias accounts and mailing lists in SOGo address book.

- Updated packages:
    + netdata v1.46.3
    + Roundcube webmail -> 1.6.8. It fixes 3 security vulnerabilities.
      FYI https://roundcube.net/news/2024/08/04/security-updates-1.6.8-and-1.5.8

## v1.0-beta6, May 31, 2024 {: #v1.0-beta6 }

- A valid license key is now required for installation.
- Improvements:
    - [web] New search bar on top-left of all web pages. You can search
      with domain name, email address, or display name, top 10 results are
      displayed, click item to visit account profile page.
    - [web] Removed component `iRedAdmin` since iRedMail Enterprise Edition
      offers same features as iRedAdmin and iRedAdmin-Pro.
    - [web] Able to set isolation level of the spam/ham auto-learning data.
      Currently 3 options are available: per-user, per-domain or server wide.
      Defaults to server wide (share learning data between all users).
    - [server] If component `BIND DNS Server` is enabled, use localhost as
      DNS server in systemd resolved service.
    - [server] Not use Google DNS servers as default upstream anymore.
      Spamhaus blocks queries from public/open DNS servers.
    - [server] Set default max connections to 1024 for PostgreSQL.
    - [server] Use systemd-timesyncd as ntp client on Ubuntu 24.04.
    - [server] Fail2ban now stores banned IP addresses in SQL database by default.
    - [server] Fail2ban now stores enabled jail names in SQL table `fail2ban.jails`.

- Updated packages:
    - Roundcube 1.6.7
    - Roundcube 1.5.7 (Ubuntu 18.04 only)
    - netdata v1.45.5

## v1.0-beta5, May 8, 2024 {: #v1.0-beta5 }

- New: iRedAPD integration.
    - Global, per-domain, per-user greylisting management.
    - Global, per-domain, per-user throttling management.

- Updated packages:
    - netdata v1.45.4

## v1.0-beta4, April 26, 2024 {: #v1.0-beta4 }

- Supports new distribution releases:
    - Ubuntu 24.04 LTS
    - OpenBSD 7.5

- Improvements:
    - Refactored Components page.

- Fixed issues:
    - [web] Not return valid data after updated per-user alias addresses.
    - [web] Can not toggle on/off password policies.
    - Not set correct owner of SOGo PostgreSQL database.
    - Can not set file permission on symbol link file.
    - Some minor issues.

- Updated packages:
    - iRedAPD v5.6.0
    - netdata v1.45.3
