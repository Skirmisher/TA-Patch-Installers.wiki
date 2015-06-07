# TOTAL ANNIHILATION UNOFFICIAL PATCH - INSTALLER DOCUMENTATION

## INTRODUCTION

There are three (well, four) installers that are part of the TA Unofficial Patch installer framework. They depend on each other in various ways, based on what each of them needs to function. They are also capable of checking for updates of each other, in the event that versions are incompatible or otherwise outdated.

### Resources
The resources installer contains the bulky content common to modern TA installs, including Cavedog music and downloadable maps, and community feature, AI, and map weapon packs. It will also copy maps, campaigns, and movies from the original TA CDs if they are available and the content is not already present in the TA directory. It is provided as a separate download from the patch system itself due to its size compounded with its rare updates. The resources installer is only launchable from the patch installer unless the patch is already installed, since the resources installer places its files in special "common" directories in preparation for the patch system.

### Patch
The brains of the operation, the patch installer contains the stuff that holds everything together. It installs the replayer, registers file associations for demos, and provides the "modstool" which manages mods installed to the patch system. It also allows the user to copy maps they want available across all their TA installs to their "common maps" directory via a special interface. For fresh installs, the patch installer requires the user to select or download the resources installer, which it then executes during the course of its installation.

### Mods
Mod installers are fairly simple: they ensure everything is updated as necessary, dump files necessary for the mod in a subdirectory of the TA folder, and register the mod through the modstool. The mod is fully dependent on the patch, but it has a much lighter impact on disk space thanks to the data redundancy the patch offers. The installer is designed to be fully customizable and easily buildable by any modder.

### All-in-one
These installers contain everything necessary to get you going with a TA mod, while letting you keep original (patched) TA alongside as a bonus. Designed as a quick 'n easy download for new players or those without the patch, the all-in-one installer holds the patch and resources installers, in addition to one mod installer, and runs them in succession for a convenient install without the user needing to download three files. Like the mod installer, a mod creator can generate one of these at will, simply by providing the required files and filling in the necessary fields.