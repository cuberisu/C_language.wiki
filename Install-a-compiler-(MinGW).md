C++ is a compiled language meaning your program's source code must be **translated (compiled)** before it can be run on your computer. VS Code is first and foremost an editor, and relies on command-line tools to do much of the development workflow. The C/C++ extension does not include a C++ compiler or debugger. You will need to install these tools or use those already installed on your computer.  

Check your MinGW installation COMMAND  
`g++ --version`  
`gdb --version`  

Download [MinGW-W64](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download)  

운영체제가 이 컴파일러를 인식하도록...   

    시스템 환경 변수 편집 >> 환경 변수 >> 시스템 변수 - Path 선택 후 - 편집 >> 새로 만들기 >> 설치된 경로\bin >> 확인  
    *default C:\Program Files\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin

Compile COMMAND `gcc 파일명.c`  
Print COMMAND `.\a.exe`  

더 편리한 환경 구축하기 (복잡함) https://rasino.tistory.com/307
