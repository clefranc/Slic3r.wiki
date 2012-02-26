Xcode 4.3 [removed](https://developer.apple.com/library/ios/#documentation/DeveloperTools/Conceptual/WhatsNewXcode/Articles/xcode_4_3.html) the ``/Developer`` directory that has historically been used for development tools on OS X.  Because of this, the Wx module necessary for Slic3r fails to install. In order to install Xcode so that Slic3r and its dependencies will build correctly, follow these steps:

* Download and install [Xcode 4.3](https://developer.apple.com/xcode/) from the Mac App Store
* Launch Xcode.app
* Open Preferences and install the Command Line Tools from the Downloads tab

Next, execute the following steps to create the needed ``/Developer`` symlinks:

    sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer /Developer
    sudo ln -s /Applications/Xcode.app/Contents/Developer/Tools /Developer/Tools

## Installing Slic3r dependencies as root
To install the Slic3r dependencies as root, execute the following steps:

    git clone git://github.com/alexrj/Slic3r
    cd Slic3r
    sudo perl Build.PL
    sudo cpan Wx

## Installing Slic3r dependencies as non-root
To install the Slic3r dependencies as non-root, first download and unpack [local::lib](http://search.cpan.org/dist/local-lib/) and execute the following commands within the newly unpacked local-lib directory:

    perl Makefile.PL --bootstrap
    make test && make install
    echo 'eval $(perl -I$HOME/perl5/lib/perl5 -Mlocal::lib)' >> ~/.bashrc
    cd
    source ~/.bashrc

Your environment is now set up for installing perl modules under ``~/perl5/`` (the above instructions assume you are using ``/bin/bash`` as your shell, please see the local::lib [documentation](http://search.cpan.org/dist/local-lib/lib/local/lib.pm) for csh instructions). Next, execute the following commands to install the Slic3r dependencies:

    git clone git://github.com/alexrj/Slic3r
    cd Slic3r
    perl Build.PL
    cpan Wx