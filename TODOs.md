Version v0.9 TODOs:

  - BUG: fix __do_spm_Ex (spminterface.h) on architecture avr51 (atmega1284p), where Z-register is not enough to store parameter [spmfunctionaddress]

  - BUG: fix updater Makefile (rulde "usbasploader.raw:"), where  objectcopy (OBC) from raw to object needs command line parameter "-B \<avr-architecture\>". In case of atmega1284p this arch is avr51 and not avr4X so it will crash in version v0.85.

  - in case of DEactivated "BOOTLOADER_CAN_EXIT" we can save some memory, because we do not need "bootLoaderExit" (bootloaderconfig.h), "nullVector" (main.c) and "leaveBootloader" (main.c)

  - in order to save again more memory create a new MACRO which may completly replaces the 1ms-delay loop within initForUsbConnectivity to an short inline-assembler 16bit countdown

  - add support for atmega324pa
  - fill gaps in fuse-settings (atmega32, atmega164 ...etc...)
  - others (fix possible bugs from reports)

also:
  - really really optimize size of the code
(rough idea for getting bootloader-section less utilized: 
If the Software-sided protection of the bootloader is active, and if the flash is big enough (>=4k?),
add at least 2 additional sections to code and move all the PROGMEM strings of the VUSB driver in such an section. (Maybe some USBdrv Code, too).
Now, with a little bit of linker-magic, move such "unimportant" data ahead of the .vectors outside the BLS.
Protect these data also via software from overwriding.)