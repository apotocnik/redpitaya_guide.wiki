#Version#
* averager_v0.11.bit ... removed obsolete FIFO after ADC
* averager_v0.10.bit ... the first implementation with ADC, averager, 1 MHz DAC and control registers for NSAMPLES, NAVERAGES, TIMING


#Memory addresses#

##Configuration - output##

0x4200_0000
* bits 7:0   : Set Trigger
* bits 8:15  : NSAMPLES
* bits 16:23 : NAVERAGES
* bits 24:24 : reset
* bits 25:31 : free

##Data##
start address: 0x4000_0000 - 0x4000_0FFF (range: 4k)


##Status - input##

0x4200_0008
* bit 1: trigger
* bit 2: finish 