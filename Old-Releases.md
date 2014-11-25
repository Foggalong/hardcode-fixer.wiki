With the release of v1.0 I thought it wise to delete the many pre-releases that I issued on GitHub. For record keeping, here they all are.

### [v0.0](https://github.com/Foggalong/hardcode-fixer/tree/fe16c7f)
Initial release of the project. The aim is to create some software that can reliably and safely fix the problem of hardcoded icons.

### [v0.1](https://github.com/Foggalong/hardcode-fixer/tree/63bdb8a)
Basic functionality is now in place. Running the script will either fix or unfix icons depending on the flag and all online files are up to date. Still to be implemented are the complete fixing list, moving to bash for operating, online database and crucially icon copying to hicolor.

### [v0.2](https://github.com/Foggalong/hardcode-fixer/tree/0cd5f8e)
Improvement on readability courtesy of Phantom94.

### [v0.3](https://github.com/Foggalong/hardcode-fixer/tree/5576b5f)
+ Switched from python3 to bash
+ Improved functionality
+ Improved efficiency
+ Doesn't currently work

### [v0.3.1](https://github.com/Foggalong/hardcode-fixer/tree/c678836)
Everything is ready now. The script has been completely rewritten in bash, tidied and cleaned and checked for all the currently supported applications. All the documentation has been updated and now it's ready to go! This is the last pre-release version and all that stands between this and a full release is having all the .desktop files verified and a final round of bug checking.

### [v0.4](https://github.com/Foggalong/hardcode-fixer/tree/30aadb4)
Decided it would be better to add features and fix all known bugs before release. Thanks to Tom van der Lee and for their brilliant help with this release.

* Added more support
* Bash standards compliance
* Existence checks on data files & directory 
* Checks wget is installed
* Added proper flag support
* Added helpful help page
* Fixed root privileges being needed unnecessarily
* Code clean up
* Place holder "unfix" mode

### [v0.5](https://github.com/Foggalong/hardcode-fixer/tree/5e10422)
* Unfixing now implemented (known issues)
* Removed Herobrine

### [v0.5.1](https://github.com/Foggalong/hardcode-fixer/tree/576219f)
+ Fixed broken unfixing mode
+ Restructured theme support lists
+ Added all four Numix icon themes
+ Added Nitrux support for all four icon themes
+ Added three new supported applications

### [v0.5.2](https://github.com/Foggalong/hardcode-fixer/tree/f72e358)
+ Added support documentation for elementary XFCE

### [v0.6](https://github.com/Foggalong/hardcode-fixer/tree/2cb28ff)
+ Fixed the beast - #15. May it never return.
+ Stopped launcher changing unnecessary parts of the icon line
+ Switched "unfix" for "revert"
+ Spelling and grammatical fixes
+ Laid path for Isis and KotusWorks support

### [v0.6.1](https://github.com/Foggalong/hardcode-fixer/tree/f3fad40)
Or "reverting" as we're supposed to call it.

* Fixed problem with TimeShift
* Fixed problem with reverting launchers

### [v0.7](https://github.com/Foggalong/hardcode-fixer/tree/434ef91)
+ Added local mode that doesn't need root
+ Added local revert mode that doesn't need root
+ Update documentation

### [v0.7.1](https://github.com/Foggalong/hardcode-fixer/tree/93f74fa)
+ Added run log
+ Added smart reversion - knows whether it needs to be local or global
+ Added GNOME Weather (Arch)

### [v0.7.2](https://github.com/Foggalong/hardcode-fixer/tree/882937f)
+ Added support documentation for KotusWorks
+ Name not necessarily unique so switched to $launcher
+ Supported parallel Steam and non-Steam local launchers

### [v0.7.3](https://github.com/Foggalong/hardcode-fixer/tree/882937f)
+ Fixed a lot of the problems we were having with permissions
- Permission problems still exist though, specifically with Arch users
- To 1337 for us