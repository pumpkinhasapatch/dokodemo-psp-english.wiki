

## Game issues

### Game does not start on my modded PSP/Vita
Make sure the game is not corrupted.
Test the game on [PPSSPP emulator](https://ppsspp.org).
If the game works on emulator but crashes on a real PSP, then the EBOOT.BIN is missing. You will need to redirect the EBOOT.BIN file to BOOT.BIN in UMDGen.

### Some translated text is not displayed correctly
The translation project is still in development. Any text that has not been discovered and translated yet will display the original Japanese text.

If you are playing on a real PSP and boot.txt patches are not displaying, you will need to redirect the EBOOT.BIN file to BOOT.BIN in UMDGen.

### Game gets stuck when Pokepi is talking
There may be an issue with KSC patches. Please report the issue with a screenshot, save state and roughly where the softlock occurred.

### Frozen black screen or crash when game starts
The game files are corrupted. Check your recent changes to the code. See the message at the bottom of this page.

### Frozen black screen or crash during gameplay
You may have written to the wrong location in your patches, overwriting game code or overflowing into other data. Check your recent changes to the code.

## Build script errors

### Build script does not start, missing tools/programs
The build script relies on external programs to convert files and patch the game. Make sure all programs needed are present in the tools folder and the correct path is provided inside the build script. Make sure your antivirus software has not blocked any of these programs.

### "Place your game ISO in the project folder" or game files are missing from the 'build' folder
You need a original copy of Doko Demo Issyo (PSP, 2004). Use a redump-verified iso file, or create a folder named 'build' and extract the game files there. If your game is in a zip, 7z, rar or other archive format, extract it to get the iso file.

### Length of string exceeded size specified by #FIXEDLENGTH!
Each string has a fixed byte length. The translated text must have the same byte length or less than the original Japanese text. Because the game uses Shift-JIS encoding, you can fit 2 English letters and some punctuation in the space of 1 Japanese character.

### WARNING : index-color conversion not supported.
Textures must be in a 8-bit indexed alpha png format. Convert images with pngquant before using GimConv.

### Filesize too large! Archive corrupt, aborting...
Files inserted into DATA.BP should be the same size as the original file. All textures should be the same width and height as the original image. Resizing files or images inside DATA.BP can cause corruption.
