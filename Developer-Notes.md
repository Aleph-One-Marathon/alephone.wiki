## Compiling on Linux

See the [[Linux Install Instructions]] page for information on dependencies. Autoconf and automake are the only developer-specific dependencies.

To build from a Git checkout or snapshot, run `./autogen.sh` instead of `./configure`. You can then run the usual `make` and `make install` steps. To create archives for distribution, run `make dist` (for the source tarball) and `make datadist` (for the scenario downloads).

## Compiling on OS X

Release binaries are built using the latest Xcode (at this writing, the 1.3b2 release was built with Xcode 10). The Xcode project is located at `PBProjects/AlephOne.xcodeproj`. Disk images are built outside of Xcode, using the script `tools/build_dmg.sh`. Note that you will need a valid Mac developer certification to run that script without modification.

You need all dependency frameworks installed in `/Library/Frameworks` before you can build. You can [download a copy](https://github.com/Aleph-One-Marathon/mac-frameworks/releases/latest) of the binary frameworks from GitHub.

## Compiling on Windows

Windows native compilation is now supported since the 1.5rc1 release, with latest Visual Studio (Visual Studio 2022 when writing this). 

The Visual Studio solution is located at `VisualStudio/AlephOne.sln`. We use the package manager Vcpkg to deal with the dependencies and you can find the instructions on how to set it up correctly in the readme located at `vcpkg/README.md`. Some dependencies installation scripts may come into conflicts (and thus fail) with the path where you installed Vcpkg but also with the path where you cloned the Aleph One repository if they contain some specific characters (like +) or spaces. Also be sure to have the English linguistic package installed in your Visual Studio in order to make it work with Vcpkg (you can use any other language but the English one must at least be installed).

Archives for release are created using the Powershell script `VisualStudio/autobuild-windows.ps1`.

## CI status

[![Build Status](https://github.com/Aleph-One-Marathon/alephone/actions/workflows/ci-build.yml/badge.svg)](https://github.com/Aleph-One-Marathon/alephone/actions/workflows/ci-build.yml?query=branch%3Amaster+)

## Release checklist

1. Update `Source_Files/Misc/alephversion.h`
1. Fill out version placeholders in Lua documentation
    * `cd docs`
    * `sed -e 's/version="SVN"/version="20150619"/g' -i '' Lua.xml Lua_HUD.xml`
    * `xsltproc Lua.xsl Lua.xml > Lua.html`
    * `xsltproc Lua.xsl Lua_HUD.xml > Lua_HUD.html`
1. Make final builds and archives for distribution, as documented above
1. Test and commit version changes above
1. Tag release in Git
1. Upload files to GitHub release page
    * 4 Mac disk images (1 standalone Aleph One, 3 bundled app + data)
    * 7 Windows zip files (1 standalone Aleph One, 3 bundled exe + data, 3 exe only)
    * 3 data-only zip files
    * 1 source tarball
    * 1 release notes document (README.md)
1. Update `_data/version.yaml` in aleph-one-marathon.github.io repository
1. Sync and rebuild alephone.lhowon.org from updated site repository
1. Announce on [Pfhorums](http://www.pfhorums.com/), [Story forum](http://forums.bungie.org/story/)

## Compatibility notes

Film playback compatibility is handled in `Source_Files/CSeries/FilmProfile.[cpp,h]`. When making a gameplay-related change after a release, set up a new profile and add handling for the newly-obsoleted profile.

Multiplayer compatibility is handled in `Source_Files/Network/network_capabilities.[cpp,h]`. When making gameplay-related or net protocol-related changes, bump `kGameworldVersion` and/or `kGameworldM1Version` as necessary.

Scenario compatibility is handled in MML, in the `<scenario id="...">` attribute. The ID should be changed whenever MML or data updates affect gameplay.

Version checks are made to updates.lhowon.org, which is a mirror of alephone.lhowon.org. When updating the web site, be sure to keep the current version-check URLs functional.

Metaserver and other online functions communicate with metaserver.lhowon.org and stats.lhowon.org. Coordinate any new online features with the admins of these sites.