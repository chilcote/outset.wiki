##Adding Your Custom Scripts

Copy your custom packages, profiles, and scripts to their respective working directories in the included `custom-outset` directory, and remove the example scripts.

![](https://github.com/chilcote/outset/wiki/images/copy_custom_scripts.png)

###Package Your Scripts

After you've added your custom packages, profiles, and scripts, and removed the example scripts, change directories to `custom-outset` and use the included Makefile to package up your files:

    $ cd ./custom-outset
    $ make pkg
    rm -f ./outset*.pkg
    rm -f ./pkgroot/usr/local/outset/*/*.pyc
    pkgbuild --root pkgroot --identifier com.github.outset.custom --version "1.0.0" --ownership recommended ./"outset-custom"-"1.0.0".pkg
    pkgbuild: Inferring bundle components from contents of pkgroot
    pkgbuild: Wrote package to ./outset-custom-1.0.0.pkg

You will see a package called `outset-custom-{VersionNumber}.pkg` where "VersionNumber" is what is defined in the Makefile.

You can use this package in your [AutoDMG](https://github.com/MagerValp/AutoDMG) workflows, or push it out with a management suite such as Munki or Casper.