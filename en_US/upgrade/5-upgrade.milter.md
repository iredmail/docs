# Upgrade milter manually

This tutorial explains how to manually upgrade the milter program to the latest
stable release.

- Visit the [milter download page](https://dl.iredmail.org/milter/) and find the
  latest release for your server. The commands below use
  `milter-v1.9.1-linux-amd64` as an example; replace the filename with the
  release you want to install.
- Run the following commands on the EE server as the `root` user to install the
  new release and restart the milter service:

```shell
cd /usr/local/bin/
wget https://dl.iredmail.org/milter/milter-v1.9.1-linux-amd64
chown milter:milter milter-v1.9.1-linux-amd64
chmod 0500 milter-v1.9.1-linux-amd64
ln -sf milter-v1.9.1-linux-amd64 milter
systemctl restart milter
```

If the new release includes SQL schema changes, milter automatically updates
the database schema when the service restarts.

The upgrade is now complete.
