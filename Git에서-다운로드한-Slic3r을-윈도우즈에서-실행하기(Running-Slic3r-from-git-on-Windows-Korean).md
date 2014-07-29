소스 코드 상태의 Slic3r은 Perl과 의존성이 설치된 상태에서 작동해야 합니다. CirtusPerl과 StrawberryPerl에서 테스트되었습니다.

Slic3r을 구동하기 위해 소스 코드를 다운로드하고, 의존성 문제를 해결하기 위해 Perl을 설치해야 합니다. 이 일련의 과정은 아래에 잘 설명되어 있습니다.

Slic3r의 압축된 소스 코드는 Github에서 다운로드할 수 있습니다. 그저, 다운로드 후에 아무 곳이나 원하시는 곳에 압축을 풀면 됩니다. 어떤 GIT 소프트웨어든 설치할 필요가 없습니다. 만약 Slic3r의 개발이나 코드 해킹에 참여하고 싶으시다면, (1) GIT이 설치되어 있지 않다면 우선 설치 후, (2) Repository를 clone하십시오.

(1) 윈도우즈용 GIT 설치

Git는 리눅스 커널의 개발용 도구로 만들어졌지만, 윈도우즈 용으로 발전하였습니다. 다음 중 기호에 맞는 것을 설치하십시오.

    윈도우즈용 GitHub는 직관화된 GUI 툴로, Github 팀에 의하여 개발되었습니다.
    TortoiseGit는 GUI 와 쉘을 통합한 구조이며, UI는 TortoiseSvn과 유사합니다.
    Msysgit. 원본 GIT와 일치하며, 명령 프롬프트와 API를 제공합니다. 위에 작성된 GUI 툴들은 Msysgit에 의존하며 내부에 Msysgit을 포함하고 있습니다.

If asked, Git bash 대신 윈도우즈 프롬프트에서 작동하는 git 툴을 선택하세요 (adjust path environment). Line ending conversions이 상관없다면, Git bash도 좋은 선택입니다.

소스 코드 Cloning하기

It all boils down to this git clone command: git clone git://github.com/alexrj/Slic3r.git The GUI counterparts provide their own way to start working with a repo, but at the end of the day it's doing a clone. Consults the corresponding help documents.

윈도우즈용 Perl 설치하기

You can choose between Citrus Perl or Strawberry Perl. Either will do. They include MinGW which faciliates installing additional Perl modules.

Citrus Perl installs cleanly into a standalone folder and won't touch the Windows system in any ways. MinGW is downloaded separately (though automatically). At the time of writing, 3D preview won't work with Citrus Perl on 64-bit Windows because its MinGW lacks FreeGLUT.

Strawberry Perl comes with the MinGW packaged in an MSI installer, and touch the environment variable such that integrates itself into the Windows shell. Side by side installation of different versions would be difficult if not impossible.
Citrus Perl

    CitrusPerl 5.14를 http://www.citrusperl.com/download.html에서 다운로드하십시오. (5.12 이상 권장)
    압축 파일을 폴더에 풉니다. C:\dev\CitrusPerl같은 적절한 장소를 선택하고, 설치 후에는 파일을 옮길 수 없습니다.
    C:\dev\CitrusPerl\bin에 있는 citrusutils.exe를 실행합니다.
    citrusutils라 불리우는 윈도우 프로그램이 실행될 것입니다.
        GCC 컴파일러를 설치하기 위해 "Set GCC" 버튼을 누릅니다.
        "Download the binary MinGW distribution used to build this Perl"를 선택후 Ok를 누릅니다. 그것은 이제 컴파일러 다운로드를 시작할 것입니다.
        컴파일러를 설치하기 원하는 폴더를 선택한 후 Ok를 누릅니다. (물론 C:\dev\CitrusPerl에 동일하게 설치하는 것도 가능합니다)
        이제 citrusperl을 종료해도 됩니다.
    C:\dev\CitrusPerl\binRun에 있는 citrusterm.bat을 실행합니다(32비트 버전을 다운로드하였다면 citrusterm32.bat로 지정되어 있을 수 있습니다), 이제 Perl 환경을 명령 프롬프트로 실행할 준비가 되었습니다.
    Then issue the following command:

cpan JSON App::cpanminus

아마 citrusterm 프롬프트를 Slic3r을 실행하거나 그것을 위해 Perl을 실행해야 할 때 매번 실행해야 할 수 있습니다. Now continue with the installing dependencies section.

Strawberry Perl

    Download a copy from http://strawberryperl.com/, 5.14 and 32 bit (even on 64-bit Windows) is tested at the time of this writing.
    Install it, following the on screen instruction. Basically that means keep clicking Next.
    Now your command prompt is loaded with Perl. You start the command prompt with...
        In the Start Menu, All Programs, then Accessories, finally Command Prompt
        Press Win+R, type cmd, then Enter.
        For Vista/Windows 7: open the Start menu, type cmd in the search box, then Enter.

Now continue with installing the dependencies section.
Installing the dependencies

The Slic3r depends on few modules. We will be downloading, compiling and installing them. The cpan tool will do the magic for us.

    First, verify your Perl command environment is working. Start the prompt as stated above, then type perl -v. You should get some meaningful message. Check your perl installation if not.
    Now cd to the folder where Slic3r source code is cloned, and proceed with the Build process to verify the dependence installed:

cd Slic3r
perl Build.PL
perl Build.PL --gui

Starting Slic3r

If you got the dependencies installed, now you could fire up the Slic3r with still in the command prompt by:

perl slic3r.pl

To start slic3r with a single click You should create a shortcut with a target that shows to the full path of the "wperl.exe" file and then the full path to Your "slicer.pl" file. For example, C:\dev\CitrusPerl\bin\wperl.exe C:\Users\YourUsername\Documents\GitHub\Slic3r\slic3r.pl

Happy Slicing!

FAQ

    Got "Can't write to cpanm home '/.cpanm' You should fix it with chown/chmod first." while issuing cpanm commands.

    You have to Shift-Right-click on the C: drive and click "Open Command Window Here" from the drop down list. Then in the command window type "mkdir .cpanm". You can close the command window and continue the install.

