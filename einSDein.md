Einstein boot-up sequence

*MOS ROM*
* memory filled with $FF
* MOS area $FB00-$FFFF zeroed
* interrupt routines set up
* 'rtc' reset to 0
* SP = $FCFF
* 8251 uart initialised @ 9600 baud
* PIA initialised
* VDP initialised
* execute system reset, set 80 col if available, draw '***  EINSTEIN  ***' logo
* enable interrupts
* detect utility ROM and CALL 001 if present

*EINSDEIN ROM*
* return immediately if GRAPH key is pressed
* detect sd-x using IO address: expect 42, return if not
* bg colour is set to red
* sd-x status is polled until top 4 bits = $D indicating device is ready
* bg colour is set to light blue
* detect sd-x using CMD_INTERFACE_DETECT command, expect $42, return if not
* bg colour is set to einstein standard dark blue
* copy items to RAM
  * low-level SDIO function, used when ROM is paged out
  * original MCAL vector table address
  * virtual disk drive selection byte
* re-direct MCAL function table
* check if there is a boot block available using CMD_INTERFACE_GETBOOT, return if not
* load 512 bytes of boot code into RAM at $8000
* jump to boot code in RAM

*Boot code*
* read sd-x status using CMD_INTERFACE_STATUS, return if interface is not ready
* read BOOT bit, return if not set
* execute new MCAL, SD_LOAD_DOS_COLD
  * load the configured DOS binary to high RAM @ $E100
  * return DOS entry point in BC - $FA00
* page in lower RAM
* set default drive = 2
* set SP
* jump to DOS entry point

*DOS250*
* is minor hack of DOS 2.05
* uses disk image in virtual drive 2: as boot disk
* will auto-execute a program called MENU.COM if present on boot drive
* executes COM file from SD card if nothing found in current drive

*wish-list*
* load DOS from image in boot drive
