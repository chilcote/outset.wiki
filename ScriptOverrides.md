##Login-Once Overrides

You may wish to update a `login-once` script from time to time, and you may also want this script to be run again for any users for whom the script has already run. One method to do so is to name the script accordingly (i.e. with a date or version in the name of the script itself), so that the script will be detected as having not been run before. However, unless you remove the previous script, this may pose a problem for future users since you now have two scripts in `login-once` that may have conflicting settings.

As of version 2.0.4, support has been added for overriding `login-once` scripts. This will allow an admin to update a script in place, and then decide if that script be run only for future users on the system, or if it will also be run for current users.

###Adding Scripts to Override

To add a script to override, create a postinstall with the following command to the pkg used to install the script. (One could also do this with a `boot-once` script). You can string as many scripts as you want:

    /usr/local/outset/outset --add-override foo.sh --add-override bar.sh

Or, you can add them individually:

    /usr/local/outset/outset --add-override foo.sh
    /usr/local/outset/outset --add-override bar.sh

This will add a key to the preference file that will look similar to this:

    <key>override_login_once</key>
    <dict>
        <key>/usr/local/outset/login-once/bar.sh</key>
        <date>2016-12-30T22:14:31Z</date>
        <key>/usr/local/outset/login-once/foo.sh</key>
        <date>2016-12-30T22:14:31Z</date>
    </dict>

When `outset` is invoked at subsequent logins, it will compare the timestamp in the plist to the timestamp in the `com.github.outset.once.plist` plist stored in the user's Preferences directory. If the timestamp in the outset plist is newer, then the script will be run again. If the timestamp is older than what is stored in the user's preference file, then it will be skipped.

###Removing Scripts

To remove a script from the array, create a `boot-once` script that runs Outset with the `--remove-override` argument. You can string as many scripts as you want:

    /usr/local/outset/outset --remove-override foo.sh --remove-override bar.sh

Or, you can add them individually:

    /usr/local/outset/outset --remove-override foo.sh
    /usr/local/outset/outset --remove-override bar.sh