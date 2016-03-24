##Running Scripts On Demand

Copy your custom profiles and scripts to their respective working directories in the included `custom-ondemand` directory, and remove the example scripts.

![](https://github.com/chilcote/outset/wiki/images/copy_ondemand_scripts.png)

###Package Your Scripts

After you've added your custom packages, profiles, and scripts, and removed the example scripts, change directories to `custom-ondemand` and use the included Makefile to package up your files:

    $ cd ./custom-ondemand
    $ make pkg
    rm -f ./outset*.pkg
    rm -f ./pkgroot/usr/local/outset/on-demand/*.pyc
    pkgbuild --root pkgroot --scripts scripts --identifier com.github.outset.ondemand --version "1.0.0" --ownership recommended ./"outset-ondemand"-"1.0.0".pkg
    pkgbuild: Inferring bundle components from contents of pkgroot
    pkgbuild: Adding top-level postinstall script
    pkgbuild: Wrote package to ./outset-ondemand-1.0.0.pkg

You will see a package called `outset-ondemand-{VersionNumber}.pkg` where "VersionNumber" is what is defined in the Makefile.

You can use this package in your [AutoDMG](https://github.com/MagerValp/AutoDMG) workflows, or push it out with a management suite such as Munki or Casper.

When you install your scripts with this method, a [postinstall script](https://github.com/chilcote/outset/blob/master/custom-ondemand/scripts/postinstall) will trigger the `on-demand` [launchd jobs](https://github.com/chilcote/outset/wiki/FAQ#what-happens-during-on-demand-jobs). 