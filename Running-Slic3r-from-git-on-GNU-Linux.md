The commands to install some of the packages are aimed at Debian/Ubuntu (apt-based) derivatives. Other distributions should have these packages, but precise names may vary and the command used to install them may be different. To see package names and commands for some other popular distributions, see the end of this page.

The following procedure has been tested on Ubuntu 12.04 LTS.

# About perl
Recommend using perlbrew.

## Install dependencies through the package manager

Install the following packages:

```` bash
sudo apt-get install git build-essential libgtk2.0-dev libwxgtk2.8-dev libwx-perl libmodule-build-perl libnet-dbus-perl libexpat1-dev

sudo apt-get install cpanminus
````

If you also want the 3D preview you need to install these too:
```` bash
sudo apt-get install libxmu-dev freeglut3-dev libwxgtk-media2.8-dev
````

There is a fair chance that your distribution will not have the cpanminus package. In that case, just install it with these two commands:

```` bash
sudo apt-get install curl
curl -L http://cpanmin.us | sudo perl - --sudo App::cpanminus
````

## Get Slic3r

```` bash
git clone https://github.com/alexrj/Slic3r.git
cd Slic3r
````

## Install dependencies

```` bash
sudo perl Build.PL
sudo perl Build.PL --gui
````

(The `--gui` one is not needed if you don't need the graphical interface.)

## Running Slic3r

Slic3r can now be run:

```` bash
./slic3r.pl
````

## Other Distributions

### openSUSE package equivalents

```` bash
zypper install curl
zypper install perl-Wx
zypper install cpanm
sudo perl Build.PL
sudo perl Build.PL --gui
````

### Fedora 17 package equivalents

```` bash
sudo yum install git curl gcc-c++ perl-Wx \
    perl-Module-Build perl-App-cpanminus perl-Moo
sudo perl Build.PL
sudo perl Build.PL --gui
````

### Fedora 18 package equivalents

```` bash
sudo yum install git curl gcc-c++ perl-Wx \
    perl-Module-Build perl-App-cpanminus perl-Moo \
    perl-Math-PlanePath perl-Boost-Geometry-Utils perl-Math-Clipper \
    perl-Math-ConvexHull perl-Math-Geometry-Voronoi perl-parent \
    perl-Growl-GNTP perl-Class-XSAccessor perl-XML-SAX-ExpatXS \
    perl-Math-ConvexHull-MonotoneChain perl-ExtUtils-XSpp \
    perl-ExtUtils-CppGuess perl-ExtUtils-Typemaps-Default \
    perl-Capture-Tiny perl-Test-Base perl-Test-Differences \
    perl-Text-Diff perl-Module-Build-WithXSpp
````

### Gentoo package equivalents

#### Via overlay:
```` bash
layman -a axs
emerge =media-gfx/Slic3r-9999
````

#### Building by Hand:
NOTE -- letting App-cpanminus do its thing on a Gentoo Linux system has a high chance of messing up your system image!  Proceed with caution.

```` bash
layman -a perl-experimental-snapshots
emerge App-cpanminus
emerge dev-perl/Moo
````

(You might still need to run `sudo perl Build.PL` and `sudo perl Build.PL --gui` after that one.)