# Requirements

You will need:
- Original game ISO
- [Project source code](https://github.com/pumpkinhasapatch/dokodemo-psp-english/archive/refs/heads/dev.zip)
- [UMDGen](https://www.gamebrew.org/wiki/UMDGen_PSP) to make changes to PSP UMD disc files.
- [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) to create .xdelta patch out of the original and modified game.
- Windows computer, or Linux system with Wine installed.

# File structure
```
patches - Text addresses to replace in [Atlas script](https://github.com/stevemonaco/Atlas) (txt) or Excel spreadsheet (xlsx) format
textures - Images in png format that will be converted to GIM
tools - Other programs used by the build scripts
```

# Using the build script
## Windows
Navigate to the project folder and run `.\build.cmd` in Command Prompt or PowerShell.

## Linux
Open a terminal, navigate to the project folder and run `build`.

## MacOS
Not tested since I don't own a Mac. Your mileage may vary.

# Create ISO with UMDGen

1. Download [UMDGen](https://www.gamebrew.org/wiki/UMDGen_PSP) to your computer and start it. This allows you to make changes to PSP UMD disc files from
the Doko Demo Issyo Portable game.
2. Choose "File -> Open Disk Image" and select the original game .iso file to load it. The .iso file should be a completely
unmodified 1.01 game and match the hash information here. You should now see this:

<img width="775" height="201" alt="image" src="https://github.com/user-attachments/assets/8cf28917-4ae0-4025-a1ff-29de72e56965" />

3. Right-click the empty space below UMD_DATA.BIN, choose "Add -> Existing folder", then select the modified PSP_GAME
folder inside your build folder with the translation changes. Make sure to choose "Yes to all" to replace the existing files.
4. While still in UMDGen, go to the PSP_GAME/SYSDATA folder. Right-click BOOT. BIN and select File Relinker > Use Selected
File as Source, then right-click EBOOT. BIN and choose File Relinker > Relink To '/PSP_GAME/SYSDIR/BOOT.BIN'. It is
important to do this correctly, otherwise the game may not load changes we made to BOOT.BIN, or it will not launch on real
consoles.
5. Save the files from UMDGen as an Uncompressed ISO (Ctrl+S) and close UMDGen.
6. Start xdelta Ul and go to the "Create Patch" tab. Choose the original game ISO and the modified ISO you just made, then it
should save a .xdelta file ~2mb at the Patch Destination.

# Create xdelta patch
Start [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher), click the arrow button to switch to Patch Creation mode. Set the Original File to your original game iso, set the Modified File to your custom game iso made with UMDGen. Then choose where you want to save your xdelta patch.