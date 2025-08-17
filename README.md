# FOnlineReloaded_GRAPHITE_INTRFACE

Interface is designated for FOnline: Reloaded S3 (or later).

This Interface is pure having tranlucent panel. Different from vanilla interface (original).

Supported resolutions are 800x600(minimal), 1024x768, 1280x1024, 
1366x768, 1680x1050, 1920x1080, 2560x1440 and 3840x2160.

# Installation guide

Q: How do I install this?
A: There're two ways:
1. Extracting the zip archive in FOnline/data folder, optionally deleting the cache and then running the game.
2. Putting file in FOnline/data folder, including it in DataFiles.cfg with data/<archive_example.zip> (as a last line preferably),
   optionally deleting the cache and then running the game.
 
# Credits

Interface has been based on work from following authors:

From base interface (PureEvil)
- drot
- DoctorEex
- Odijsuppi

Derived to this interface by Ermac.

Used work from: https://github.com/ErmacMKIII/FOnline2S3_GRAPHITE_INTRFACE

# Screenshots

Screenshots how it looks in the game.

![Alt text](SCREENSHOTS/LoginScreen.jpg?raw=false "Login Screen")

![Alt text](SCREENSHOTS/WorldMap.jpg?raw=false "Global Map")

![Alt text](SCREENSHOTS/Ingame.jpg?raw=false "Ingame")

# Directories and files
```
# Directory Structure
├───FILES
├───INTRFACE_PRODUCTION
├───INTRFACE_SOURCE
├───PRODUCTION
├───Program
├───RELOADED_TRICK
├───SCREENSHOTS
└───SOURCE
```
Explanation:

- FILES	              => Contains unpacked finished interface files (art, effects & fonts).
- INTRFACE_PRODUCTION => Contains generated output interface files by 3rd party program.
- INTRFACE_SOURCE     => Contains source input files for being 'baked' by 3rd party program.
- PRODUCTION          => Contains finished packed interface files (release).
- Program             => Contains 3rd party program. Requires coding experience and some intergrated development environment: Eclipse, Apache NetBeans IDE or any else. Language is Java.
- RELOADED_TRICK      => Some changes to the interface before 'PRODUCTION'
- SCREENSHOTS         => Contains screenshots for README.md. Including GIMP files.
- SOURCE              => Contains source image (.xcf) and image files (various formats) for the interface.