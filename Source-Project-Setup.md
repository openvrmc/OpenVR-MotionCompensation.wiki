This project was setup with VS 2019 

Download or clone the source from a git client of your choice

## Boost
### Manually
- Goto https://sourceforge.net/projects/boost/files/boost-binaries/1.63.0/
- Download Boost 1.63 Binaries (boost_1_63_0-msvc-14.0-64.exe)
- Install Boost into OpenVR-InputEmulator/third-party/boost_1_63_0
### vcpkg
- clone https://github.com/microsoft/vcpkg to ~\projects\vcpkg
- cd ~\projects\vcpkg
- .\bootstrap-vcpkg.bat
- add ~\projects\vcpkg to PATH
- cd ~\projects\OpenVR-MotionCompensation
- vcpkg integrate install
- vcpkg install boost:x64-windows

## Qt 
- Goto https://download.qt.io/official_releases/qt/5.13/5.13.0/
- Download the Qt 5.13.0 exe
- Run the Qt installer (Install it to "c:\Qt")

## Qt VS Tools
- Open Visual Studio 2019
- Go to the menu Extensions and click Manage Extensions 
- Click "Online" in the left tab
- In the search box in the upper right type in "Qt" 
- Find "Qt Visual Studio Tools" in the results and click the download button
- Close Visual Studio

## Open Solution
- Open 'VRInputEmulator.sln' with Visual Studio 2019
- Go to menu Build and click Build Solution

## Scan Qt Dependencies
- open a command prompt got to <project_root>/client_overlay/bin/
- run windeployqt.bat 
- ensure there is a qtdata folder and qt dlls in <project_root>/client_overlay/bin/win64/

## Create installer
- go to https://sourceforge.net/projects/nsis/files/NSIS%202/2.33/
- download and run the nsis-2.33-setup.exe
- go to <project_root>/installer/
- right click the installer.nsi file and Compile NSIS Script
- the installer exe will be built into the same directory
