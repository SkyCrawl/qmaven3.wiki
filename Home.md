Welcome to QMaven's wiki! Use menu on the right to find the desired article.

Let's use this page as a common ground for all Wiki pages. As such, we have to explain several things.

## QMaven's folder structure

QMaven uses three different file-system locations to store its files:

1. `<app-folder>` -> `/share/<static-data>/.qpkg/QMaven3`
2. `<data-folder>` -> `/share/<static-data>/.qpkg/.maven`
3. `<m2-folder>` -> `/<user-home>/.m2`

Notes:
* The `<static-data>` folder is usually one of `MD0_DATA`, `HDA_DATA`, `CACHEDEV1_DATA`. If you don't know, use the `/sbin/getcfg QMaven3 Install_Path -f /etc/config/qpkg.conf` command to find the exact location for you.
* The `<m2-folder>` is actually created and managed by Maven - it is only mentioned here so that you don't have to search for it. The `<user-home>` placeholder denotes the HOME folder of the user who executed the `mvn` command.

## QMaven's log files

Currently, there's only the installation log: `<app-folder>/install.log` or `/var/log/coldsweat-install-tmp.log` (if installation was __really__ not successful).
