## Backup and Restore
For Backups and Restores from the command line, the pvptools package provides the `backup.php` script. Except for the running phpVideoPro installation and the PHP CLI binary, it has no additional requirements.

### Configuration
The [configuration](Configuration) is similar to that of the other scripts. For each of your _phpVideoPro_ installations (probably only one), there are 3 things to configure:
 * the base directory of your _phpVideoPro_ installation (required to include the API)
 * the ID of the admin user (to make sure you can access all data)
 * whether all existing movies should be removed prior to a movie restore

### Syntax
To see what parameters the script expects, simply run it without any parameters specified.

### Backup
To create a backup, call the script with 3 parameters:
 1. the name of the phpVideoPro installation you configured above
 1. the literal word _backup_
 1. what you want to backup: _movie_, _sysconf_, or _cats_
Now keep in mind that everything is written to the standard output, so you need to redirect the output to a file in order to store the backup. An example call
 could look like this:
```
./backup.php demo backup movie >movies_2009-05-12.pvp
```

For a test if everything works, better take something smaller (e.g. _sysconf_) and do not redirect the output. If you see regular error messages, something went wrong. But if you see undefinable binary stuff, it probably worked :-)

### Restore
For a restore, things look a bit different. First, the file will be read from disk, and need to reside within the backup directory specified in your _phpVideoPro_ configuration. Next, the backup type (_movie_, _sysconf_, _cats_) will be automatically detected. Which leaves us again with three parameters:

 1 - the name of the installation you configured above
 2 - the literal word _restore_
 2 - the name of the file (without path) to restore from

So again, an example could look like that:
```
./backup.php demo restore movies_2009-05-12.pvp
```

Now you either get error messages, or the restore succeeded.
