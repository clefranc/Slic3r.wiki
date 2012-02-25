Xcode 4.3 removed the ``/Developer`` directory that has historically been used for development tools on OS X.  Because of this, a number of the modules necessary for Slic3r fail to install. In order to install Slic3r from git on Mac OS X Lion, execute the following steps:

* Download and install [Xcode 4.3](https://developer.apple.com/xcode/) from the Mac App Store
* Launch Xcode.app
* Open Preferences and install the Command Line Tools from the Downloads tab

Next, execute the following steps to install Slic3r from git:

    sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer /Developer
    sudo ln -s /Applications/Xcode.app/Contents/Developer/Tools /Developer/Tools
    git clone git://github.com/alexrj/Slic3r
    cd Slic3r
    sudo perl Build.PL
    sudo cpan Wx