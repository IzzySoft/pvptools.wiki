Starting with v0.3 of the pvptools package, all configuration takes place in the file `pvptools.config.php`. This has several advantages compared with the previous behaviour (having the configuration within each file at the top of it):
 * one central point for configuration
 * no duplicate settings
 * easier updates
The only disadvantage I can see so far is that now each script loads all configuration items (even those it doesn't need) - but who cares for that?

### Structure of the configuration file
Still, the configuration file is a PHP source file - which will simply be included by the scripts. This means, we need to stick to PHP code rules.

The file is split into sections (separated by double-line comments) and sub-sections (separated by single-line comments). For this article, only the first section (named "Configuration") is of interest - everything outside that is to be considered "code" that should not be changed by the user. So the following paragraphs will deal with the sub-sections of the _Configuration_ section.

### Global Configuration
The first sub-section deals with the setup of your _phpVideoPro_ installation(s). Since the pvptools scripts utilize the _phpVideoPro_ API, they need to know where to find it - and who is the _admin_ in that installation, having the required permissions. As you could have multiple installations on the same server, these settings are arranged as an array - and its settings will be explained here reflecting the shipped example configuration:

| **Setting** | **Default value** | **Explanation** |
|-----------|-----------------|---------------|
|`$instance["demo"]->dir`|'/var/www/phpvideo'|"Root" directory of the phpVideoPro installation|
|`$instance["demo"]->adminID`|1|The userID of the _admin_ user. If you don't know it, look it up in the phpVideoPro Web Interface (menu _Admin › Usermanagement_)|
|`$myinstance`|'demo'|If you have only one installation (or just want to work with one of them), define it here. If you have multiple instances and need the scripts to work on all of them, comment this out. This will affect the syntax of the scripts (which then expect the instance name as first parameter).|

### IMDB Updater Settings
The next sub-section deals with the settings for the two IMDB Updater scripts. So if you don't want to use them, you can skip this.

| **Setting** | **Default value** | **Explanation** |
|-----------|-----------------|---------------|
|$instance["demo"]->imdbid|TRUE|movie updater: whether to scan for IMDB IDs and update them if found|
|$instance["demo"]->rating|TRUE|movie updater: whether ratings should be updated when found|
|$stopafter|200|on each run, do not process more entries (movies) than defined here|
|$ignore_cat|"cat_videoclip"|movie updater: if a movie belongs to one of the categories mentioned here, skip it. Values must be comma-separated.|
|$skip_id|array()|movie updater: array of IDs to skip. Please see the corresponding article for details.|
|$skip_to|1|at what index the script shall start|
|$stop_at|100|at which index the script shall stop processing. Please see the corresponding article for details on these settings.|
|$write_yt|TRUE|movie updater: whether to update the movies entry if the movie title and year match|
|$write_aka_yt|TRUE|movie updater: whether to update the movies entry if one of the AKAs and the year match|
|$write_yf|FALSE|movie updater: whether to update the movies entry when only the year matches (dangerous!)|
|$write_yd|FALSE|movie updater: whether to update the movies entry when year and director match|
|$report_nochange|TRUE|name updater: whether names with already set and correct ID should be logged nevertheless|
|$compare_mode|equal|name updater: How to compare names. See the corresponding page for details on the available modi.|
|$update_name|FALSE|name updater: whether an existing names IMDBID should be updated if it already was set, but we found the same name with a different IMDBID. This _could_ be the same person - but as well a completely different one.|

### Backup Script Settings
This script only has one special setting: `$instance["demo"]->cleandb` (set to `TRUE` in the shipped config) defines whether movies already existing in the database should be deleted prior to a movie restore. Usually you will want them to be deleted first, since you want to restore the state of the backup. However, setting this to `FALSE`, movies from the backup would simply be appended - which of course can (and in most cases will) cause duplicates.
