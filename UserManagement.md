The `user.php` script allows you to manage your phpVideoPro users from the command line. Called without any parameters, it will show its syntax - so you don't need to return to this page everytime :)

### Syntax
The script expects some parameters, depending on the action to execute:

| **Action** | **Parameters** |
|----------|--------------|
|adding a user|add <login> <password> <permissions>|
|removing a user|remove <login> ![cascade|keep]|
|changing permissions|perms <login> <permissions>|
|changing the password|pass <login> <password>|
|display account details|show <login>|
|list all defined users|list|

 * *<login>* means the user login in question
 * *<password>* of course is the password of that user
 * *<permissions>* is a string where the "key letters" of the permissions to set are simply concatenated. These "key letters" are the bold ones here: <b>A</b>dmin, <b>B</b>rowse, a<b>D</b>d, <b>U</b>pdate, de<b>L</b>ete. For the parameter, they are case insensitive. Thus the string "bdu" would mean the permissions Browse, Add, and Update.
Missing permissions will be set to FALSE. In order to remove all permissions, simply set the string to ".".

### Removing a user
Removing a user is a special case. If you just use `remove johndoe`, it will probably fail if _johndoe_ still owns some media (this protection was added with _phpVideoPro_ v0.9.5). So you can decide whether you simply want to drop those media (specify `remove johndoe cascade`), or let them be owned by the _admin_ user, specifying `remove johndoe keep`.

**Attention:** Be careful when you want to remove a user on a _phpVideoPro_ installation prior to v0.9.5 - that protection is not there then, and the user will be dropped without warning - while the media previously owned by that user will be orphaned!
