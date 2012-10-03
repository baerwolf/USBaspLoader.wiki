Version v0.9 TODOs:

  - add support for atmega324pa
  - repair updater in case HAVE_SPMINTEREFACE is DEactivated
  - fix missing comma in bootloader__do_spm for atmega1284p
  - size optimize code (some 8kb devices won't work at the moment because of to large .vectors)
  - fill gaps in fuse-settings (atmega32, atmega164 ...etc...)
  - (fix typo "Schematic.txt" instead "Schematic**s**.txt" within Readme.txt)
  - others (fix possible bugs from reports)

also:
  - check atmega168
  - maybe add autoselection of features to the Makefile.inc
  - really really optimize size of the code