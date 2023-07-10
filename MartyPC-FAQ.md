## What machine should I use for MartyPC?

* I'd recommend in general using the IBM 5160 XT machine type. Operationally, both machines are nearly identical, with the differences in circuitry on the motherboard only causing the most infinitesimal timing differences. If there is software that will only run on a 5150 and not a 5160 I am not aware of it. The 5160 BIOS is much improved, and the latest 5160 BIOS will boot much faster on MartyPC due to special handling of the memory test.

## Don't 8088MPH and Area5150 require a 5150?

* No, both will run fine on an IBM 5160 XT machine, and in fact I did all my debugging for those demos while running the 5160 machine.

## Which BIOS should I use?

* The included GLaBIOS generally works well. If you're interested in authenticity though, I recommend using the latest 1986 XT BIOS. See the [ROMs](https://github.com/dbalsom/martypc/wiki/ROMs) page for more info.

## What version of DOS should I use?

* It's tempting to load up MS-DOS 6.22, and it will work, although this isn't exactly period-accurate and you will have slightly less RAM available. For the 5150 and 5160, I would generally recommend MS-DOS 3.30, although you will want to supplement it with a nice text editor program. I generally use the one built into Norton Commander. Avoid MS-DOS 4, it was considered bad, even back in the day. 

## I'm having trouble with the mouse / mouse drivers won't load.

* If you don't have one, you'll need to load a mouse driver in DOS to support a mouse.
* Newer versions of ctmouse are not compatible with the 8088 or CGA. An old copy of the Microsoft mouse drivers is ideal. If I can find an older version of ctmouse that works well with MartyPC I will bundle it with the distribution.

## Infocom titles don't display correctly!

* Make sure you have either ANSI.SYS or NANSI.SYS (if using FreeDOS) loaded in the DEVICE line of your CONFIG.SYS. 

