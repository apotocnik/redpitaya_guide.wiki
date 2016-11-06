#Version#
* averager_v0.17.bit ... Added DDS divition factor for arbitrary DDS frequency scaling
* averager_v0.16.bit ... DAC with 125MHz/4 = 31.25 MHz
* averager_v0.15.bit ... DAC with 125MHz/128 = 0.9765625 MHz
* averager_v0.14.bit ... DAC with 125MHz/32  = 3.90625 MHz
* averager_v0.13.bit ... LED status shows samples and finish, data_in is ADC data
* averager_v0.12.bit ... improved sample_hold.v module, now it is not writing to unknown address, faster by 1 clk, data_in set to 1
* averager_v0.11.bit ... removed obsolete FIFO after ADC
* averager_v0.10.bit ... the first implementation with ADC, averager, 1 MHz DAC and control registers for NSAMPLES, NAVERAGES, TIMING


#Memory addresses#

##Data##
0x4000_0000 - 0x4000_0FFF (range: 4k ... 1024 x 32bit )

##Configuration - output##

0x4200_0000
* bits 7:0   : Set Trigger
* bits 8:15  : NSAMPLES
* bits 16:23 : NAVERAGES
* bits 24:24 : reset
* bits 25:31 : DDS clk selector

0x4200_0008
* bits 7:0   : N/A reserved for input
* bits 8:15  : free
* bits 16:23 : free
* bits 24:31 : free

##Status - input##

0x4200_0008
* bit 1: trigger (clk*(25-Set Trigger))
* bit 2: finish 
* bit 3:7: free