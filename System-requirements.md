The Melbis Shop 6 program complex consists of two parts: a client application and server scripts. The following conditions are required for their correct operation.

**Client application**

* OS of Windows family (32/64): XP/Vista/7/8/10/11
* Processor: not lower than Pentium II class
* Minimum resolution: 1366x768
* Minimum hard disk space: 200 MB (excluding store data), SSD recommended
* NTFS file system
* Unhindered operation of the FireBird Embedded DBMS
* Internet connection: no worse than 200kbps modem connection

**Server part**

* OS: Windows Server, Linux, CentOS, Debian, Ubuntu, FreeBSD (or Docker environment)
* Processor: not lower than Pentium III class
* Minimum hard disk space: 20 MB (excluding store data), SSD is recommended for confident operation of the caching system.
* Web Server: Apache 2.4 or Nginx 1.26, with the ability to specify settings via `.htaccess` and the presence of `mod_rewrite`, `mod_headers`, and `mod_expires` modules.
* Installed PHP 8.3 interpreter with additional modules: `ioncube`, `iconv`, `curl`, `json`, `mysqli`, `xml`, `zip`, `gd` (with FreeType and JPEG support), and `apcu`.
* MySQL 8.4 DBMS
* Ability to set the necessary rights for php-scripts, providing the creation and deletion of other files and directories of any nesting.
* Ability to upload files to the server through php-scripts.
* Additional recommendations when choosing hosting: ability to install and run cron scripts.

**Recommended PHP settings:**

* `display_errors = On`
* `max_execution_time = 30`
* `memory_limit = 512M`
* `post_max_size = 100M`
* `upload_max_filesize = 100M`
* `date.timezone = "UTC"`
* `apc.enabled = 1`
* `apc.shm_size = 128M`
* `apc.enable_cli = 1`
* It is desirable to have automatic backup of your account.