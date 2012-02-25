Xcode 4.3 removed the /Developer filesystem that has historically been used for Development Tools.  Because of this, a number of the modules necessary for slic3r fail.  In order to install slic3r on MacOSX Lion, execute the following steps:

Download and install Xcode 4.3 from the Macintosh App store.

sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer /Developer <BR>
sudo ln -s /Applications/Xcode.app/Contents/Developer/Tools /Developer/Tools <BR>
git clone git://github.com/alexrj/Slic3r <BR>
cd Slic3r <BR>
sudo perl Build.PL <BR>
sudo cpan Wx