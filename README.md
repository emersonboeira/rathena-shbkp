# rathena-shbkp
My repo for semi-automatic rAthena server backup with Shell Scripts.

# Installation
Clone this repo to your server:

```git clone https://github.com/emersonboeira/rathena-shbkp.git```

**TIP**: To add your own name to the destination backup project folder you can run:

```git clone https://github.com/emersonboeira/rathena-shbkp.git Custom_Fsolder/```

May be necessary to change the script permission to allow it to run:

```chmod +x backup_server.sh```

Copy the config_backup_template.conf as config_backup.conf:

```cp config_backup_template.conf config_backup.conf```

**IMPORTANT:** Update the information on the ```config_backup.conf``` file according to your server information. To do so, open the ```config_backup.conf``` file with nano and change it:

```nano config_backup_conf```

After updating the information on the config file, exit nano with ```CRTL+X```, then press ```Y``` to save the data, and then ```ENTER``` to confirm saving the file.

# Config_Backup File Information:
**BACKUP_DIR** -> Folder or directory where the data will be saved.

**CONF_IMPORT_SRC** -> Path to the rAthena conf/import folder, to save the server configuration, like exp rate or drop rate.

**DB_USER** -> MariaDB user for the rAthena server.

**DB_PASS** -> MariaDB password for the rAthena server.

**DB_NAME** -> MariaDB database for the rAthena server.

# Running the backup:
Go to the project folder and run the script:

```./backup_server.sh```