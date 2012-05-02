* Install git if you don't have already (http://code.google.com/p/msysgit/downloads/list?can=3&q=official+Git). Choose to run git from Windows prompt (adjust path environment) instead of git Bash. Line ending conversions don't matter, choose the default.

* Download CitrusPerl **5.14** (preferred over 5.12) from http://www.citrusperl.com/download.html

* Open the command prompt and cd to the directory where you downloaded the CitrusPerl installer. Then type:

```
citrusperl-msw-x86-5-14-r12 -d C:\dev
```

where you must change `citrusperl-msw-x86-5-14-r12` to the name of the file you downloaded.

Then you can just copy and paste the following lines as they're written here:

```
C:\dev\CitrusPerl\x86\5-14\bin\relocateperl
C:\dev\CitrusPerl\bin\citrusterm32
```

Note that citrusterm32 opens a terminal where all perl/cpan paths are setup correctly. Don't exit from this terminal, otherwise you'll need to run citrusterm32 again before issueing the following commands.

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