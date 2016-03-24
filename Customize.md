##Adding Your Custom Scripts

Use the included `custom-outset` directory to package up your custom packages, profiles, and scripts to be run by Outset. Remove the example scripts, then add your files to the respective directories.

![](https://github.com/chilcote/outset/wiki/images/copy_custom_scripts.png)

###Packaging Your Custom Scripts

After you've added your custom files and removed the example scripts, change directories to `custom-outset` and use the included Makefile to package up your files:

    $ cd ./custom-outset
    $ make pkg
    rm -f ./outset*.pkg
    rm -f ./pkgroot/usr/local/outset/*/*.pyc
    pkgbuild --root pkgroot --identifier com.github.outset.custom --version "1.0.0" --ownership recommended ./"outset-custom"-"1.0.0".pkg
    pkgbuild: Inferring bundle components from contents of pkgroot
    pkgbuild: Wrote package to ./outset-custom-1.0.0.pkg

You will see a package called `outset-custom-{VersionNumber}.pkg` where "VersionNumber" is what is defined in the Makefile.