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


### [v0.8](https://github.com/Foggalong/hardcode-fixer/tree/2fc5a15)
This is a pretty hefty release. If you've used the script previously you'll be best to revert everything using your current version and then refix with this new version.

+ Now depends on ```curl```, no longer ```wget```
+ Added version checking for script
+ Added version checking for fix-list (using ```curl```)
+ Avoided unnecessary downloading of list
+ [Separate development version](https://github.com/Foggalong/hardcode-fixer/tree/master/dev) to avoid problems like [this](https://github.com/Foggalong/hardcode-fixer/commit/9ba9449a8cad73594ac53eb6dbf370170f315bf4)
+ [Python rewrite available](https://github.com/Foggalong/hardcode-fixer/blob/master/dev/fix.py) for those who'd prefer


### [v0.8.1](https://github.com/Foggalong/hardcode-fixer/tree/c6dff81)
I was hoping to have the two major outstanding issues fixed for this release but it seems that is not to be so. Oh well.

+ Updated documentation
+ Support for more applications
+ Fixed echo errors
+ Updated fix.py (dev)


### [v0.8.2](https://github.com/Foggalong/hardcode-fixer/tree/f0140a9)
There's not much left to do now. There'll be a version where all the launchers are finally verified and fixed any remaining formatting problems but that's it. v0.8.3 will be the last prerelease as long as nothing else major crops up.

+ Finally works on elementary OS through reimplementing ```$IFS```
+ Fixed issued with Arch through proper useage of ```$SUDO_USER```
+ Added new Kotus icons
+ Added support for new applications


### [v0.9](https://github.com/Foggalong/hardcode-fixer/tree/b5cdd1e)
I've made a lot of changes, justifications for which are below.

* Cleaned code
	* Switched to condensed if/while statements
	* Using 'if ! statement' rather than passing
	* Timeout as function
	* Repeated variables predefined
	* Formatting corrections as function
	* Consistent multiline echo format
	* Cleaner markdown

* Removed smart reversion
	Smart reversion was initially introduced to make up
	for gaps in my bash knowledge. Now I have a better
	command of the language the new way thing are fixed
	means it doens't matter if a launcher is fixed multiple
	times.

* Removed local storage
	We no longer utilise a data direcotry stored on the
	local computer. I made this decision while refactoring
	the fixing code and noticed that parts of the script
	required internet access but downloaded other files
	wither the logic that it would be good to have them
	stored offline.

* Steamlined updating
	* fix.sh doesn't require a seperate file containing the date
	* app list doens't require a seperate file containing the date
	* Removed automatic fix.sh updating
		Because this script is packaged in the AUR, the bpkg, and
		potentially elsewhere in future having an internal update
		mechanism will only confuse things.

* Better error handling
	* Function for error + timeout (gerror)
	* No longer removes data dir if error occurs


### [v0.9.1](https://github.com/Foggalong/hardcode-fixer/tree/19500d2)
It occurred to me while working on 0.9.2 (previously to be 0.9.1) that every time I clone this repo I'm also cloning all of the documentation. To fix this I've switched to using for GitHub's inbuilt wiki feature for additional documentation.