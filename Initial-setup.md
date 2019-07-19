Work in progress - based on the original
- install Visual studio community
- clone https://github.com/microsoft/vcpkg to `~\projects\vcpkg`
- clone https://github.com/ValveSoftware/openvr to `~\projects\openvr`
- cd `~\projects\vcpkg`
- `.\bootstrap-vcpkg.bat`
- add `~\projects\vcpkg` to `PATH`
- clone the repo to `~\projects\OpenVR-MotionCompensation`
- `cd ~\projects\OpenVR-MotionCompensation`
- `vcpkg integrate install`
- `vcpkg install boost:x64-windows`
- go to https://www.qt.io/download
- download
- set location to `~\projects\Qt`
- leave chosen `Developer and designer tools` and under `Qt 5.13.0` select `MSVC 2017 64bit`


All of the project paths are setup based on relative folders to this projects directory.  If you want custom paths, here is an example of altering variables on user-project files `cd ~\OpenVR-MotionCompensation\client_overlay` and create `client_overlay.vcxproj.user` with content (with adjusted user and version path):

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="14.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <QTDIR>C:\foobar\Qt\5.13.0\msvc2017_64</QTDIR>
  </PropertyGroup>
</Project>
```

