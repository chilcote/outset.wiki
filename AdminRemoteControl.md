### Admin Remote Control

The ARD kickstart script in the boot-every is a great way to keep your admin privileges on your managed computers.

    #!/bin/bash
    sudo /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate -configure -access -on -users "admin" -privs -all -restart -agent;
    sudo /usr/sbin/systemsetup -setremotelogin on;