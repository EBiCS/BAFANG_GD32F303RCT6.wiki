# Welcome to the Wiki of the EBiCS@Bafang project!

This firmware works for the Bafang M510, M560 and M820 middrives and the CR A101.C Hub motor controller at the moment.

Disclaimer:  
* This is a hobby project. All you are doing with this project is on your own risk. The authors do not accept any liability for damage to property or personal injury!
* It is strongly recommented to use a fuse between controller and battery.  
* There is no power reduction on low voltage or high motor temperature at the moment, you have to keep an eye on these values yourself!  
This feature is available from [Commit f915817](https://github.com/EBiCS/BAFANG_GD32F303RCT6/commit/f91581798ea3dee249d1ff1104f94187e041df82) but not in the latest official release.
* There is no restriction on battery and motor current settings, so don't blame the authors, if you burn your system because of excessive power demand!  

Ready to use bin files can be found in the [releases area](https://github.com/EBiCS/BAFANG_GD32F303RCT6/releases).  
The list of working/not working features can be found in the change log of each release.

The bin files can be flashed with the [Open Bafang Canable Tool](https://github.com/mdi-9/bafang_canable_pro/releases) or with the original BESST tool.  
The position sensor calibration has to be executed once after flashing the firmware.

The canable tool can be used to setup most relevant parameters, but some fields have a different meaning than in the original Bafang firmware and some fields have no function at all yet, see the screenshots in the readme.

Attention: the button "Torquesensor Calibration" is used to reset all parameters to their default values!

For discussion visit the [Endless Sphere forum](https://endless-sphere.com/sphere/threads/foc-open-source-firmware-for-bafang-can-bus-controllers-with-gd32f303-processor.128869/)  

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.
