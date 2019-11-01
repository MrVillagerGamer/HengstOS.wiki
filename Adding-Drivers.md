# Adding Drivers
This page details the process in adding drivers. WARNING: This page describes features that are not yet implemented, but are planned to be implemented in the near future.
# Doing it
Place your driver's code into the "ramdisk/HengstOS/System32/Drivers/" directory, then compile the driver and link it in the same directory using "make drivers". Then you need to update the file "ramdisk/HengstOS/System32/Drivers/PCIConfig" with your driver's information. Once the drivers have been compiled and linked and you've updated the contents of PCIConfig.ini, execute the command "make all" to update the cdrom.iso file with the data in the ramdisk/ directory. Then boot HengstOS, and it will read from the "PCIConfig" file, and load the drivers using information specified in that file. Your driver should be initialized, if you haven't gotten any syntax errors. If you do get a syntax error on boot, double check that the syntax of "PCIConfig" is correct.
# Updating PCIConfig
## PCIConfig criteria
The criteria section of device configuration specifies the device validation checks, so that the operating system can decide whether the device exists or if the device does not exist.
- vendor: specifies the vendor id of the device
- device: specifies the device id of the device
- class: specifies the class code of the device
- subclass: specifies the subclass code of the device
- interface: specifies the interface code of the device
## PCIConfig details
The details section of the device configuration determines how the driver should be displayed on screen, whether on boot or at the entrance of a command. This section is the most basic of the two
- name: specifies the display name of the driver
- version: specifies the display version of the driver
- description: specifies a description of the driver
- load: specifies a load mode, "auto" for automatic or "request" to ask the user whether to load it
- author: specifies the author to be displayed on screen
## PCIConfig example code
The driver will be located at Z:\HengstOS\System32\Drivers\Ether\RTL8139, therefore the namespace must be Ether and the
driver must be RTL8139, here is the code for the RTL8139 driver configuration:
```
namespace Ether
  driver RTL8139
    criteria
      class 01
      subclass 01
    details
      name RTL8139 Driver
      version 0.1
      author Braiden Hengst
      load auto
      description An Ethernet driver.
```