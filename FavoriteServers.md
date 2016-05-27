You can set your favourite servers at first login with Outset for a particular user with this script in the `login-once` folder.


*Requires at least macOS 10.11*

    #!/bin/bash
    if [[ $USER == "admin" ]]; then
      /usr/bin/sfltool add-item -n "ServerOne" com.apple.LSSharedFileList.FavoriteServers "vnc://admin@serverone.edu";
      /usr/bin/sfltool add-item -n "ServerTwo" com.apple.LSSharedFileList.FavoriteServers "vnc://admin@servertwo.edu";
      /usr/bin/sfltool add-item -n "SharePoint" com.apple.LSSharedFileList.FavoriteServers "afp://admin@sharepoint.edu/repo";
    fi