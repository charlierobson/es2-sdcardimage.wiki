# CLOAD (2ClF)
* [SP = ffc9]
* 41e6 = current token value?
* call 293 - define drive, turn on tape motor, find header
* hl = 41e7, (1 before input buffer unless a parameter is supplied)
* test for 'cload?' ((hl)==b2), if so -> 2c29
* 2c27: a=0 (sets Z, used later), bc=232f
* find filename if any, if none -> 2c39
* [ get string into ACC, is storage device number? ]
* 2c3d: (4121) = hl ; storage device number OR NAME required from tape, else 0 in ACC
* 2c40: call NEW

* [does load]

* 2c77 is when load is finished
* hl points to 1st byte past end of program


# 1b4d: (NEW)
* start of basic -> HL
* TROFF, AUTO off
* write 0,0 at (hl) thus erasing current program
* reset variables pointer
* reset SYSTEM entry vector
* clear variable type declaration table
* clear error (40f2)
* clear error trap line (40f0)
* clear last statement (40f7)
* get RAMTOP (40b1) 
* set next usable string location string space ptr (40d6)
* RESTORE
* get EndOfBasic (40f9)
* store as array/free space ptr
* call init trap (41bb)
* get string ptr, set as stack ptr
* set up string work areas
* reset printer
* CALLs Disk BASIC link at 41BEH prior to return !!!!!!!!!!

* clears 40dc
* push 0
* push bc [2c43]
* -> rets to caller


