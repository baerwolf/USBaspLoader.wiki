Version v0.9 TODOs:

  - add support for atmega324pa
  - repair updater in case HAVE_SPMINTEREFACE is DEactivated
  - fix missing comma in bootloader__do_spm for atmega1284p
  - size optimize code (some 8kb devices won't work at the moment because of to large .vectors)
  - fill gaps in fuse-settings (atmega32, atmega164 ...etc...)
  - (fix typo "Schematic.txt" instead "Schematic**s**.txt" within Readme.txt)
  - remove "allhexfiles" residuals
  - others (fix possible bugs from reports)

  - implement size-check

also:
  - check atmega168
  - maybe add autoselection of features to the Makefile.inc
  - really really optimize size of the code
(rough idea for getting bootloader-section less utilized: 
If the Software-sided protection of the bootloader is active, and if the flash is big enough (>=4k?),
add at least 2 additional sections to code and move all the PROGMEM strings of the VUSB driver in such an section. (Maybe some USBdrv Code, too).
Now, with a little bit of linker-magic, move such "unimportant" data ahead of the .vectors outside the BLS.
Protect these data also via software from overwriding.)