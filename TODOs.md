Version v0.9 TODOs:

  - BUG: fix __do_spm_Ex (spminterface.h) on architecture avr51 (atmega1284p), where Z-register is not enough to store parameter [spmfunctionaddress]

  - BUG: fix updater Makefile (rulde "usbasploader.raw:"), where  objectcopy (OBC) from raw to object needs command line parameter "-B \<avr-architecture\>". In case of atmega1284p this arch is avr51 and not avr4X so it will crash in version v0.85.

  - in case of DEactivated "BOOTLOADER_CAN_EXIT" we can save some memory, because we do not need "bootLoaderExit" (bootloaderconfig.h), "nullVector" (main.c) and "leaveBootloader" (main.c)

  - in order to save again more memory create a new MACRO which may completly replaces the 1ms-delay loop within initForUsbConnectivity to an short inline-assembler 16bit countdown

  - add new feature "spmmagic" protecting BLS from wrong calls to spm-interface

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





#define HAVE_FASTWAIT	0
static void initForUsbConnectivity(void)
{
#if HAVE_FASTWAIT
    /* (0.25s*F_CPU)/(4 cycles per loop) ~ (65536*magicwait)
     * F_CPU/(16*65536) ~ magicwait
     * F_CPU / 1048576 ~ magicwait
     */
    uchar magicwait = 1 + (F_CPU/1048576);
#endif
    usbInit();
    /* enforce USB re-enumerate: */
    usbDeviceDisconnect();  /* do this while interrupts are disabled */
#if HAVE_FASTWAIT
    asm volatile (
      /*we really don't care what value Z has...
       * ...if we loop 65536/F_CPU more or less...
       * ...unimportant - just save some opcodes
       */
"sleeploop:" 	"sbiw	r30,	1	\n\t"
		"sbci	%0,	0	\n\t"
		"brne	sleeploop \n\t"
      : "+d" (magicwait)
      :
      : "r30","r31"
    );
#else
    _delay_ms(255);
#endif
    usbDeviceConnect();
    sei();
}
