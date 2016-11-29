#Quick Instructions#
* Make sure that all the cores are created in Vivado. To do so source make_course.tcl in the base folder in Vivado.
* Adjust make_project.tcl file and source it in the base folder.

#Quick Description#
* DAC is constantly running at 3.90625 MHz.
* Trigger is obtained from the binary counter and bit position selector based on the Trigger selector from GPIO. Trigger selector = 0 gives trigger frequency of cca. 1 second. Trigger selector = 15 works well for the averager.
* Averager: After reset is released, averager waits for the positive edge of the trigger. Once the trigger is detected averager measures NSAMPLES points with full 125 Mbit/s rate. With the next trigger again NSAMPLES are measured and added to the previous set in the BRAM memory. This is repeated NAVERAGES-times after which finish bit is asserted. A new measurement can be started only after new reset has been set.
* Server program must be compiled and executed on the Red Pitaya Linux. It waits for the configuration data and start signal from the client. When the measurement is finished server sends NSAMPLES of data to the client.
* Client is a Qt python program running on any machine in the network. It has a user interface were one can set Servers IP address, log2(NSAMPLES), log2(NAVERAGES) and Trigger selector. Measurement is started by pressing the Start button. The client can be run from any Qt python console. I use PythonXY distribution which installs all the necessary python packages including Spyder, Qt IPython, etc.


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

