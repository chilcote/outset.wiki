# An outset script to keep Safari bookmarks consistent across a fleet of lab machines

### Payload
`/Library/Profiles/StudentSafari.mobileconfig`  
`/Users/Shared/Bookmarks/student/Bookmarks.plist`  
`/usr/local/outset/login-privileged-every/StudentSafari.sh`  

### Login Privileged Every script

```
#!/bin/sh

if [[ `logname` == student ]]; then

sudo /usr/bin/profiles -I -F "/Library/Profiles/StudentSafari.mobileconfig" -U student

# Keep or update bookmarks
/usr/bin/ditto /Users/Shared/Bookmarks/student/Bookmarks.plist /Users/student/Library/Safari/
/usr/sbin/chown -R student:staff /Users/student/Library/Safari

fi
```

### Post install script

```
#!/bin/bash

# Hide /Users/Shared/Bookmarks folder for untampering
chflags hidden /Users/Shared/Bookmarks

# Keep outset permissions
sudo chown root:wheel /usr/local/outset;
sudo chmod -R 755 /usr/local/outset/login-*
```

### Munki install check script

In my munki repo I keep a check to make sure the Bookmarks.plist is in place, if not re-install pkg:

```
#!/bin/bash
if [ ! -f /Users/Shared/Bookmarks/student/Bookmarks.plist ]; then
	# run munki run
	exit 0
else
	exit 1
fi
```