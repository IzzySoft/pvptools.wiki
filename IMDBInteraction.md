### Get IMDB IDs for your movies
The script `get_movie_ids.php` is intended to find the IMDB IDs for those of your movies which have them not yet associated, and update them into your database. The added plus of these IDs is found in multiple things:
 * when viewing an entry, a click on its title can bring you directly to the corresponding IMDB page (instead of issuing a search to find it)
 * it gives you the possibility to do the same for the crew members (as described on the page [GetNameIMDBIDs](#getNameimdbids)) Just to give a few examples.

#### How it works
The script issues a search for the movies title against the configured IMDB site. Then, the result set is evaluated for different criteria: Did the title match 100%? Or did one of the movies AKAs match? Is it the same year? The same director? Depending on your settings, the movies record then is updated when certain criteria match:

| **Setting** | **Description** | **Safe?** | **Value in the shipped version** |
|-----------|---------------|---------|--------------------------------|
|`$write_yt`|100% match on title and year|Yes, it is! |TRUE|
|`$write_aka_yt`|100% match on title and year for AKA|Yes, it is! |TRUE|
|`$write_yf`|100% match on year, take 1st entry, i.e. the first AKA listed|Not really - causes many false positives|FALSE|
|`$write_yd`|100% match on year and director|To some degree - causes some false positives|FALSE|
On a run against a database with 500 entries, the script automatically identified 270 movies with only 3 false positives (all of them caused by the `$write_yd` mode, while `$write_yf` was not used at all since it causes too many false positives), which is not that bad.

#### How to use the script
To put the hard issue first: It is not that easy as just to adjust the values and run the script once - you will need multiple executions for sure, with changed values. It is never a bad idea to keep track what is done, so better do all things in small steps. This can be done with the `$skip_to` and `stop_at` settings, picking a subset of all your entries. You can also exclude entries using the `$skip_id` array. The values assigned to these variables refer to the set of movies selected - so the same number may refer to a different movie on a subsequent run, if there have been some movies updated meanwhile.

A good process may look like this:

 1. Check the [settings](Configuration) in the configuration file and make sure that the directory and the ID of the admin user are correct (the latter you find on the [User Management page](https://github.com/IzzySoft/phpVideoPro/AdminManual#usermanagement) page of _phpVideoPro_). The next two settings (update the IMDBID and the rating) you will probably have set to TRUE.
 1. Set all "writes" to FALSE, take the first group of movies i.e. by setting `$skip_to=1` and `$stop_at=100`. Run the script from the command line, while (optionally) spooling it's output to a file, e.g. `./get_movie_ids.php demo | tee update.log` - this way you can verify the output even if it's off of your terminal
 1. Watch the output for the word "MATCH" (yes, uppercase) - that's where the script found something. If there are no false positives, you can set the corresponding "writes" (see above table) to TRUE and run the script again. Otherwise, you may restrict your "frame" by playing with the `$skip_to` and `$stop_at` parameters, or simply exclude the number in the square brackets by adding it to the `$skip_id` array (comma separated values between the parenthesis)
 1. Move on to the next "frame" by increasing the `$skip_to` and `$stop_at` values

#### Conclusion
While this looks like a lot of work, it is still much faster than updating all database entries manually. And the lazy can just use the first two "write" vari
ables, do a fast run, and have at least some of the movies updated without too much work ;)


### Get IMDB IDs for your movies Crew Members
The script `get_name_ids.php` is intended to find the IMDB IDs for the people in your database - i.e. directors, actors, composers - and update their entries accordingly. This is only done for people associated with movies having already an IMDB ID - since this way we can be more sure to identify them correctly. This means, you either already had retrieved your movie data with the IMDB feature in the past - or you will have to run the [GetMovieIMDBIDs script](#getmovieimdbids) first. Running this second script will require much less work than the other, and adding the plus of bringing you directly to the associated IMDB page for the crew members when clicking their buttons.

#### How it works
The script will first query your database for all movies having an IMDB ID associated. Next, it retrieves the crew information from the IMDB, and compares the names with those you have set for your movies. If it finds a match, the crew members entry in your database is updated. What is considered to be a match, again depends on your [settings](Configuration):

| **Setting** | **Description** | **Safe?** | **Value in the shipped version** |
|-----------|---------------|---------|--------------------------------|
|`$compare_mode`|How the names should be compared|Depends on setting (see below)|"equal"|
|`$update_name`|When we found the same name with a different IMDB ID, shall we create a new record?|Yes - but not always wanted|FALSE|

A word to the `$update_name` setting: It is unlikely to be used at all - I cannot think of a possibility if you not manipulated your database manually. But unlikely does not mean impossible - so if that happens, you can either ignore it (FALSE) - or decide to have a new person entry created in your database, and that ID associated with the movie then. More important is the compare mode used:

| **Compare Mode** | **Description** | **Safe?** |
|----------------|---------------|---------|
|"equal"|Literally comparision of the strings, case sensitive|Absolutely|
|"binary"|Almost the same, but binary safe - probably not needed|Absolutely|
|"binary_i"|As binary, but case insensitive|Probably|
|"soundex"|Names sound similar. Has many false positives|No|
|"metaphone"|As "soundex", but much fewer false positives. A good helper for those vowels with accents ;)|Somehow|

#### How to use the script
This script is much easier to use than the [GetMovieIMDBIDs script](#getMovieimdbids), and you will be finished much faster. Chances for "false positives" are much lower, since here we already have a reference (via the movies IMDB ID). Though, you will need more than one run for the best results. If you don't care for "as many as possible", you can be done in one run with `$compare_mode` set to "equal" - this will probably already match 80% of the referenced c
rew members, maybe even more. But again, we describe here how to get most out of it:

 1. Check the [settings](Configuration) in the configuration file and make sure that the directory and the ID of the admin user are correct (the latter you find on the [User Management page](https://github.com/IzzySoft/phpVideoPro/AdminManual#usermanagement) page of _phpVideoPro_).
 1. Set `$compare_mode="equal"`, `$skip_to=1`, and `$stop_at=999999` (or higher ;)), and run the script with its output spooled to a file, e.g. `./get_name_ids.php demo | tee update.log`
 1. Check the output. It is easy to tell which entries have been updated. If you get lost in a too large file, just run the same command again with `$report_nochange=FALSE` (so it does not mention those entries it did not need to touch), optionally move your previous log file away. Now you should easily see which names could not be updated and why.
 1. Based on the results of the previous step, you may decide to run the script again using a different compare mode. This time, you may also want to go by little steps - or skip some entries: Play with `$skip_to`, `$stop_at`, and the `$skip_id` array as suited (the latter is explained on the [GetMovieIMDBIDs page](#getMovieimdbids)).

#### Conclusion
If you have been running the [GetMovieIMDBIDs script](#getMovieimdbids) before, or always gathered your data with the IMDB feature, at least the first run is worth it - it takes you a minute to set it up and start it, and then you can leave it alone ;)
