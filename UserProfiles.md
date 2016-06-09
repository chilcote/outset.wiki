##Install User Level Profiles

Outset is great for installing user level profiles to specific users.

Two parts to it:
- Place the .mobileconfig in /Library/Profiles/   
- Place your script to install the profile in `login-once`

####An example pkg you can build:

/payload/Library/Profiles/StudentSystemPrefs.mobileconfig  
/payload/usr/local/outset/login-once/StudentSystemPrefs-10.11.1.sh
    
    #!/bin/sh
    if [[ $USER == "student" ]]; then
        /usr/bin/profiles -IvF "/Library/Profiles/StudentSystemPrefs.mobileconfig"
    fi

This targets this profile to be installed for **only** the `student` account, other accounts such as `staff` or `admin` won't get this profiles installed when login-once runs as the script will simply exit.

#### Updating this user level profile
I version these user level outset scripts in their file name so if I ever need to update that profile I can still use it with as login once. The outset plist knows it ran StudentSystemPrefs-10.11.1.sh, and not the new StudentSystemPrefs-10.11.2.sh for example.