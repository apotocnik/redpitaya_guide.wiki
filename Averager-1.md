#Version#
* averager_v1.00.bit ... First draft


#Memory addresses#

##Data##
0x4000_0000 - 0x4000_0FFF (range: 4k ... 1024 x 32bit )

##Configuration - output##

0x4200_0000
* bits 7:0   : bit 1: reset
* bits 15:8  : Trigger selector
* bits 23:16 : NSAMPLES
* bits 31:24 : NAVERAGES

##Status - input##

0x4300_0000
* bit 1: finish
* bit 7:2 : free
