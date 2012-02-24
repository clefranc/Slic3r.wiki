Xcode 4.3 removed the /Developer filesystem that has historically been used for Development Tools.  Because of this, a number of the modules necessary for slic3r fail.  In order to install slic3r on MacOSX Lion, execute the following steps:

sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer /Developer
sudo ln -s /Applications/Xcode.app/Contents/Developer/Tools /Developer/Tools
git clone git://github.com/alexrj/Slic3r
cd Slic3r
sudo perl Build.PL
sudo cpan Wx