![ART](logo.png)
Welcome to the ART-DOC wiki!


## About

Welcome to the home page of ART, a [free, open-source](https://www.gnu.org/philosophy/philosophy.html), cross-platform 
raw image processing program. 
ART is a derivative of the popular [RawTherapee](http://rawtherapee.com), trading a bit of customization and control over various processing parameters for a simpler and (hopefully) easier to use interface,
while still maintaining the power and quality of RawTherapee.

## Downloads

- **Binaries of the latest stable version** are available at: https://bitbucket.org/agriggio/art/downloads/
- Other binaries (nightly builds and/or optimized builds for specific architectures):
  - Optimized Windows binaries: https://keybase.pub/gaaned92/ART-W64NightlyBuilds/
  - Windows nightly builds: https://github.com/aferrero2707/art-win64/releases
  - Linux AppImages: https://github.com/aferrero2707/art-appimage/releases
  - PPA for Ubuntu and derivatives: https://launchpad.net/~dhor/+archive/ubuntu/myway
  - Packages for OpenSuse: https://build.opensuse.org/package/show/home:polslinux:ART/ART
  - Packages for ArchLinux and derivates (via [AUR](https://aur.archlinux.org)): https://clttr.info/art-aur
  - Experimental Mac OSX builds (please test!): https://github.com/aferrero2707/art-win64/releases/tag/continuous 

- Source code is available at: https://bitbucket.org/agriggio/art/src

## Features

At a first glance, ART appears very similar to RawTherapee. The [Getting Started](http://rawpedia.rawtherapee.com/Getting_Started) page of [RawPedia](http://rawpedia.rawtherapee.com/) can be used to get a first idea of how the program works.

Compared to RawTherapee, ART differs in the following main aspects:

- The user interface and the underlying processing pipeline have been significantly restructured, with many tools removed, some new tools added, and several tools rewritten and/or refactored. 

- Various new tools for performing local edits have been added, with support for various masking modes (both drawn and parametric).

- A new automatic perspective correction tool (taken from [darktable](http://darktable.org)) has been added.

- Better metadata handling (thanks to the [exiv2](http://exiv2.org) and [exiftool](http://exiftool.org) libraries), with (optional) support for reading and writing XMP sidecar files.

- Support for Canon CR3 raw files, thanks to [LibRaw](https://www.libraw.org) (for decoding) and exiftool (for metadata handling).
  **Important:** the Canon 1D X Mark III has a new CR3 format, which is not supported yet. If you have the camera and are willing to contribute, please get in touch with the LibRaw folks!

- Star ratings and colour labels can be loaded and stored from/to XMP sidecar files.

- Snapshots are now permanent, saved in the processing profiles.

- Processing profiles have `.arp` extension instead of `.pp3`, to avoid conflicts with RawTherapee.

- The "inspector mode" tool of the file browser has been significantly enhanced.

## Status

The current version is 1.7.1. It was released on December 24th 2020.

## Documentation

Written documentation is mostly non-existent at the moment, sorry
(however, for some concepts, [RawPedia](http://rawpedia.rawtherape.com) can still be useful.) There is a user forum at [pixls.us](https://discuss.pixls.us/c/software/ART).

- [ART quick start guide](Quickstart)

- [Notes about the processing pipeline](Pipeline)

- [Keyboard shortcuts](Shortcuts)

- [Local editing with layers and masks](Localediting)

- [Area masks: creating polygonal shapes](Shapes)

- [User commands](Usercommands)

- [Adding support for custom (non-raw) image formats](Customformats)

- [An introduction to ART (external blog post)](https://yap.bozart.eu/articles/art/intro/index.html)

- [Troubleshooting Canon CR3 support (external blog post)](https://garridodiaz.com/canon-cr3-support-in-linux-using-art-rawtherapee-clone/)

- Troubleshooting lens corrections support: [Windows](https://discuss.pixls.us/t/art-new-releases/16500/36), [Linux AppImage](https://discuss.pixls.us/t/appimage-lens-correction/18199/2)

- [ART French community website](https://artherapee.fr/), with links, tutorials, and forum for French-speaking users.

### Video demos

- [Mask creation](ART-masks-demo.mp4)

- [Automatic perspective correction](ART-perspective-correction-demo.mp4)

- [Dynamic range manipulation](ART-dynamic-range-demo.mp4)

- [Metadata synchronization (with digiKam)](ART-metadata-demo.mp4)

- [ART video tutorials (external, in French)](https://www.youtube.com/playlist?list=PLZOdZMT41b7Wr4aPKpQutXQY9ImTl_N1J)


## Compilation instruction

See [RawPedia](http://rawpedia.rawtherapee.com/Main_Page#Compiling). The only difference between compiling RawTherapee and ART is that ART depends also on the [exiv2](http://exiv2.org) library.

## License 

ART is released under the [GNU General Public License version 3](https://www.gnu.org/licenses/gpl.html).