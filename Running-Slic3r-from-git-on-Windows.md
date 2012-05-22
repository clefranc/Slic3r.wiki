* Install git if you don't have already (http://code.google.com/p/msysgit/downloads/list?can=3&q=official+Git). Choose to run git from Windows prompt (adjust path environment) instead of git Bash. Line ending conversions don't matter, choose the default.

* Download CitrusPerl **5.14** (preferred over 5.12) from http://www.citrusperl.com/download.html

* Open the command prompt and cd to the directory where you downloaded the CitrusPerl installer (It is recommended to extract it to "C:\dev\CitrusPerl". Then type:

```
\bin\citrusutils.exe


```
(If this does not work, it is possible to open it by browsing to the directory and double clicking it)

A window called citrusutils will be opened.
Click the "Set GCC" button to set the GCC compiler.
Select "Download the binary MinGW distribution used to build this Perl and click Ok.
It will now start downloading the compiler.
Select the Folder where you would like to install the compiler and click Ok.
You can now close the citrusperl utilities.

```
Navigate to <the path where you installed citrusperl>\CitrusPerl\bin\citrusterm.bat

(it might be called citrusterm32.bat if you downloaded the 32-bit version)

```
(Again, you can also open it by double clicking it)
This will open the command window.
You will need to open this command window every time you want to open slic3r!
Now cd to the directory where you want to install your Slic3r repository (it could be under your Documents directory, for example) and continue copying and pasting the following commands:

```
git clone git://github.com/alexrj/Math-Libm.git
cd Math-Libm
perl Makefile.PL
dmake
dmake install
cd ..
cpan Capture::Tiny JSON ExtUtils::CppGuess Module::Build::WithXSpp Math::Geometry::Voronoi Boost::Geometry::Utils Class::XSAccessor
git clone git://github.com/alexrj/Slic3r.git
cd Slic3r
perl Build.PL
```

Now you're ready to launch Slic3r by typing:

```
perl slic3r.pl
```