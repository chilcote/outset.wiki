### Admin Remote Control

The ARD kickstart script and to activate SSH in the boot-every folder is a great way to keep your admin privileges on your managed computers.

    #!/bin/bash

    # Kickstart admin user Apple Remote Desktop control
    sudo /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate -configure -access -on -users "admin" -privs -all -restart -agent;
    
    # Turn on SSH remote login
    sudo /usr/sbin/systemsetup -setremotelogin on;