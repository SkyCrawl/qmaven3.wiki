Welcome to QMaven's wiki! Use menu on the right to find the desired article.

Let's use this page as a common ground for all Wiki pages. As such, we have to explain several things.

## QMaven's folder structure

QMaven uses two different file-system locations to store its files:

1. `<application folder>` -> `/share/<static-data>/.qpkg/QMaven3`
2. `<data-folder>` -> `/share/<static-data>/.qpkg/.maven`

Notes:
* The `<static-data>` folder is usually `MD0_DATA`, `HDA_DATA`, `CACHEDEV1_DATA` etc.
* If you don't know, use the `/sbin/getcfg QMaven3 Install_Path -f /etc/config/qpkg.conf` command to find the exact location for you.

## QMaven's log files

Currently, there's only the installation log: `<application-folder>/install.log` or `/var/log/coldsweat-install-tmp.log` (if installation was __really__ not successful).
