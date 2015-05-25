# ADDPMECC

SAMA5Dx and some AT91SAM9 devices require PMECC configuration block in first sector of boot flash memory to enable hardware PMECC.

ADDPMECC is simple util which add pmecc block to the bootstrap image binary file which could be written trought mtd device to flash in linux.
This allow update bootstrap in flash from linux system without Atmel's SAMBA utils. 

