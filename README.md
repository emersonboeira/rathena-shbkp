# rathena-shbkp
My repo for semi-automatic rAthena server backup with Shell Scripts.

# Installation
Clone this repo to your server:

```sh
git clone https://github.com/emersonboeira/rathena-shbkp.git
```

**TIP**: To add a custom name to the destination backup project folder you can run:

```sh
git clone https://github.com/emersonboeira/rathena-shbkp.git Custom_Folder/
```

May be necessary to change the script permission to allow it to run:

```sh
chmod +x backup_server.sh
```

Copy the config_backup_template.conf as config_backup.conf:

```sh
cp config_backup_template.conf config_backup.conf
```

**IMPORTANT:** Update the information on the ```config_backup.conf``` file according to your server information. Open the ```config_backup.conf``` file with ```nano``` and update it:

```sh
nano config_backup.conf
```

After updating the information with ```nano```, exit it by pressing ```CRTL+X```, then press ```Y``` to save the changes, and then ```ENTER``` to confirm it.

# Config_Backup File Information:
**BACKUP_DIR** -> Folder or directory where the data will be saved.

**CONF_IMPORT_SRC** -> Path to the rAthena conf/import folder, to save the server configuration, like exp rate or drop rate.

**DB_USER** -> MariaDB user for the rAthena server.

**DB_PASS** -> MariaDB password for the rAthena server.

**DB_NAME** -> MariaDB database for the rAthena server.

# Running the backup:
Go to the project folder and run the script:

```sh
./backup_server.sh
```