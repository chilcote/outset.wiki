## Network Timeout

By default, during `boot-once` runs, Outset will wait for an active network connection before continuing. It will also disable the loginwindow while `boot-once` packages, profiles, and scripts are being processed. This is to discourage users from logging in and potentially interrupting any jobs you have running.

Now, this is great for small `boot-once` items, like installing a config file or running a series of `defaults` commands. However, if you are installing a large software package (I.e. Adobe CCP installers), or running a script that will take a long time to finish, the default user experience may not be what you want, and your users may complain that their Macs are "taking a long time to boot" or they may get impatient and shut down the Mac.

Additionally, you may be working in a lab environment where Macs are being restored locally and may not have an active network connection when you are booting them up.

You can change this setting in two ways, either by bundling your own preference file or programmatically editing the existing one. To do the former, edit the [example plist](https://github.com/chilcote/outset/blob/master/support-files/com.chilcote.outset.plist) to include the values you wish to set, and package this plist to be installed in `/usr/local/outset/share/`.

If you want to change these values on systems that are already deployed, you can do so programmatically.

### Changing the Network Timeout

By default, Outset will check every ten seconds for a valid network connection, for a total of 180 seconds (three minutes). If you want to change this value, create a `boot-once` script that runs `defaults` with the desired value. Also, due to the nature of `defaults`, you may need to also ensure the permissions of the plist do not get set to `rw------` by following up with a `chmod`.

For example, if you want to increase this value to five minutes, use:

    /usr/bin/defaults write /usr/local/outset/share/com.chilcote.outset.plist network_timeout 300
    /bin/chmod 644 /usr/local/outset/share/com.chilcote.outset.plist

If you want to decrease this value to 20 seconds, use:

    /usr/bin/defaults write /usr/local/outset/share/com.chilcote.outset.plist network_timeout 20
    /bin/chmod 644 /usr/local/outset/share/com.chilcote.outset.plist

This will result in a preference file that will look similar to this:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
        <key>ignored_users</key>
        <array/>
        <key>network_timeout</key>
        <integer>20</integer>
        <key>wait_for_network</key>
        <true/>
    </dict>
    </plist>

### Removing the Network Timeout Requirement

If you don't want Outset to wait for a valid network connection at all (and you don't want it to suppress the loginwindow process while running scripts) you can change the `wait_for_network` value to boolean `false`.

    /usr/bin/defaults write /usr/local/outset/share/com.chilcote.outset.plist wait_for_network -bool false
    /bin/chmod 644 /usr/local/outset/share/com.chilcote.outset.plist

This will result in a preference file that will look similar to this:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
        <key>ignored_users</key>
        <array/>
        <key>network_timeout</key>
        <integer>180</integer>
        <key>wait_for_network</key>
        <false/>
    </dict>
    </plist>
