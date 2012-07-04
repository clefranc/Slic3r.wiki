The commands to install some of the packages are aimed at Debian/Ubuntu (apt-based) derivatives. Other distributions should have these packages, but precise names may vary and the command used to install them may be different.

## Install dependencies through the package manager

Install the following packages:

```` bash
sudo apt-get install git build-essential libgtk2.0-dev libwxgtk2.8-dev libwx-perl libmodule-build-perl

sudo apt-get install cpanminus
````

There is a fair chance that your distribution will not have the cpanminus package. In that case, just install it with these two commands:

```` bash
sudo apt-get install curl
curl -L http://cpanmin.us | perl - --sudo App::cpanminus
````

## Clone the git repository

You might want to change into a special directory that holds any source code you download:

````bash
mkdir src
cd src
````

Then get Slic3r:

```` bash
git clone https://github.com/alexrj/Slic3r.git
cd Slic3r
````

## Install misc. perl dependencies through cpanm

Next you need to install some perl packages. Some of these may already be available in your package manager. The difference is that the `cpanm` version should be newer, but will require automatic compilation.

If your package manager has a version of `Wx` >= `0.9901` you could replace that large package with:

```` bash
sudo apt-get install libwx-perl
````

The command to install all of the dependencies through `cpanm` is: (assuming `cpanminus` was in your repositories)
```` bash
sudo cpanm --install Boost::Geometry::Utils Math::Clipper \
    Math::ConvexHull Math::Geometry::Voronoi Math::PlanePath Moo Wx Growl::GNTP
````

If you had to manually download the `cpanm` script, replace `cpanm` with `./cpanm` in the command above.

## Build Slic3r

Now that the dependencies are set, go ahead and build Slic3r

```` bash
perl Build.PL
./Build
````

## Running Slic3r

Slic3r can now be run:

```` bash
./slic3r.pl
````

### openSUSE package equivalents

```` bash
zypper install curl
zypper install perl-Wx
zypper install cpanm
sudo cpanm --install Boost::Geometry::Utils Math::Clipper \
    Math::ConvexHull Math::Geometry::Voronoi Math::PlanePath Moo Wx Growl::GNTP
````





