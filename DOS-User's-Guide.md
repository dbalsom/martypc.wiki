I cannot make a comprehensive User's Guide to DOS here - after all, there were entire books written for that purpose. But I hope to cover some situations you may encounter setting up a machine in MartyPC.


## International Keyboards

MartyPC's keyboard emulation is transparent to keyboard layout. To use an international keyboard layout with your emulated computer, you'll need to tell the emulated operating system what sort of keyboard you have. 

For DOS 3.30 and later, this was done with the KEYB command.

For example, to switch to an Italian layout using code page 850, you would type:

`KEYB IT,850 C:\DOS\KEYBOARD.SYS`

More info on the use of the KEYB command can be found here:
[http://info.wsisiz.edu.pl/~bse26236/batutil/help/KEYB_S.HTM](http://info.wsisiz.edu.pl/~bse26236/batutil/help/KEYB_S.HTM)