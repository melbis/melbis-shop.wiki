Melbis Shop 6 program complex consists of two parts: client application and server scripts. The following conditions are required for their correct operation.

**Client application**

* OS of Windows family(32/64): XP/Vista/7/8/10
* Processor: not lower than Penitum II class
* Minimum resolution: 1366x768
* Minimum hard disk space: 200 MB (excluding store data), SSD disk recommended
* NTFS file system
* Unhindered operation of the FireBird Emmbed DBMS
* Internet connection: no worse than 200kbps modem connection

**Server part**

* OS: Windows Server, Linux, CentOS, Debian, Ubuntu, FreeBSD
* Processor: not lower than Penitum III class
* Minimum hard disk space: 20 Mb (excluding store data), SSD-disk is recommended for confident operation of the caching system.
* Apache 2.4, Ngnix 1.26, the ability to specify settings via .htaccess and the presence of mod_rewrite module.
* Installed PHP 8.3 interpreter with additional modules: ioncube, iconv, curl, json, mysqli, xml, zip.
* MySQL 8.4 DBMS
* Ability to set the necessary rights for php-scripts, providing the creation and deletion of other files and directories of any nesting.
* Ability to upload files to the server through php-scripts
* Additional recommendations when choosing hosting:
* Ability to install and run cron scripts.

**Recommended PHP settings:**
* display_errors On
* max_execution_time 30
* memory_limit 512M
* post_max_size 100M
* upload_max_filesize 100M
* It is desirable to have automatic backup of your account