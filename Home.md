## Welcome to the open-programmer-windows-gui wiki!

### Graphical interface for Windows
OpenProg is a C++ application written with Visual C++ 6 and MFC.
A screenshot of OpenProg:
Screenshot
Only the basic programming functions are implemented; it was the fist GUI of the project, but currently development continues on OPGUI, so it may be dismissed in the future.
It has the advantage of working without any additional library.
Usage is the same as OPGUI; works with XP, VISTA, 7, 8.

Command-line options are:
-d <device> , selects a target
-r <file name> , reads the target and writes to file
-w <file name> , writes a file to the target
-gui , do not exit after writing or reading (only if -w or -r are specified)
You can find more info on the OpenProg and Opgui user's guide or in the source code guide.

It may be of interest the fact that the DDK (driver development kit) is not required for compilation; I link explicitly to the system library hid.dll and manually load the functions needed.

Download application ... or sources (Visual Studio 6 workspace)