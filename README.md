LinkPi encoders customization for ENC*

Inspire customization ideas for LinkPi models using HI3516, HI3520, HI3521, HI3531, SS524, SS528, SS626, SS928: ENC1, ENC1V2, ENC2, ENC5, ENC9, ENCSH, ENCSHV2, MINI, ENC1Pro, ENCS1Pro, DEC2, ENC*, and many others...

Many thank to:
https://github.com/matiaspl/LinkPi-ENCx

https://github.com/tomaae/Linkpi-Monitor

https://github.com/GodsQuantum/LinkPi-Companion

There are 2 types/formats of firmware updates: thru the admin webpage or USB stick (use the USB if web version fails or you want to replace everything).

The list with available firmware can be found here (just add the firmware you need from the list at the end, hit enter and will download automatically):
http://help.linkpi.cn:5735/upgrade/SS524/update/


The USB firmware updates can be found here (just replace the date with the newest version):

http://help.linkpi.cn:5735/download/upgrade.html?type=rootfs&date=20260930&chip=SS524&aliase=encshv2

https://www.yuque.com/linkpi/encoder/kpvg3mbg5ussrx69

Unzip the USB version on a FAT32 drive root directory (will be 10+ files and is way bigger / approx 200Mb than the web firmware / only 20-40Mb)

Connect SSH to the IP displayed on the front using root / linkpi.cn 
I use WinSCP, Putty, etc.

After connecting, navigate to: /link/webflex (where you will find the php files / for beginners: may need to exit to the root like in the screenshots to see all the folders)

