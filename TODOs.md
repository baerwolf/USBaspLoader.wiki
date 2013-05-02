later Version TODOs:

  - ATmega2561: ../firmware/spminterface.h:151:3: error: #error "bootloader__do_spm is not located after interrupts - sth. is very wrong here!"

  - implement all USB releated stuff as USBPublic
  - declare USBPublic as static (usbconfig.h) and adapt usbdrv correctly in order to save some bytes of memory

  - implement serial as credits
  - clean up spminterface and main

  - fix complete "BUILDING AND INSTALLING" section of Readme.txt - this is still the old description of the preSPM-days!!

  - remove Changelog.txt, since it is git tracks changes now

  - Fix some datatype within main-code (main.c). Esp. use new "usbMsgLen_t" instead of uchar in USBFunctionSetup(). Also use "usbMsgPtr_t" instead uchar*.

  - fix "Error: symbol `__clearram' is already defined"

  - Makefile *clean rules do not work properly in windows

  - set EIND register on devices which use it to defined values at init3
    (use clearram code for it - http://gcc.gnu.org/onlinedocs/gcc/AVR-Options.html)

  - implement codesizeoptimization of tinyUSBboard patch

  - really really optimize size of the code
(rough idea for getting bootloader-section less utilized: 
If the Software-sided protection of the bootloader is active, and if the flash is big enough (>=4k?),
add at least 2 additional sections to code and move all the PROGMEM strings of the VUSB driver in such an section. (Maybe some USBdrv Code, too).
Now, with a little bit of linker-magic, move such "unimportant" data ahead of the .vectors outside the BLS.
Protect these data also via software from overwriding.)
