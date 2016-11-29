#Memory addresses#

##Data##
0x4000_0000 - 0x4000_0FFF (range: 4k ... 1024 x 32bit )

##Configuration - output##

0x4200_0000
* bits 7:0   : bit 1: reset
* bits 15:8  : Trigger selector
* bits 23:16 : NSAMPLES
* bits 31:24 : NAVERAGES

0x4200_0008
* bits 15:8  : Nboxcar, nor N = 0, boxcar reset and output = direct signal
* bits 17:16 : DDC control: 0 = direct signal, 1 = DDC, 2 = 0, 3 = 1

##Status - input##

0x4300_0008
* bit 1: finish
* bit 7:2 : free



#Versions, Tests#
* averager_v1.07.bit ... added new boxcar filter
* averager_v1.06.bit ... added boxcar filter
* averager_v1.05.bit ... simple DDC, two averagers
* averager_v1.04.bit ... simple DDC
* averager_v1.03.bit ... DAC switch DAC frequency: 31.25 MHz
* averager_v1.02.bit ... DAC frequency: 31.25 MHz
* averager_v1.01.bit ... True ADC input, DAC frequency: 1.953125 MHz
* averager_v1.00.bit ... Averager.v has artificial input of sample and initial values of nsamples-sample

