# Adding Drivers
This page details the process in adding drivers. WARNING: This page describes features that are not yet implemented, but are planned to be implemented in the near future.
# Doing it
Place your driver's code into the "ramdisk/HengstOS/System32/Drivers/" directory, then compile the driver and link it in the same directory using "make drivers". Then you need to update the file "ramdisk/HengstOS/System32/Drivers/PCIConfig" with your driver's information. Once the drivers have been compiled and linked and you've updated the contents of PCIConfig.ini, execute the command "make all" to update the cdrom.iso file with the data in the ramdisk/ directory. Then boot HengstOS, and it will read from the "PCIConfig" file, and load the drivers using information specified in that file. Your driver should be initialized, if you haven't gotten any syntax errors. If you do get a syntax error on boot, double check that the syntax of "PCIConfig" is correct.
# Updating PCIConfig
## PCIConfig criteria
- vendor: specifies the vendor id of the device
- device: specifies the device id of the device

