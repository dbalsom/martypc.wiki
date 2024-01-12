## General Issues

### Why is MartyPC so slow? Why can't it run on my 10 year old computer?

* MartyPC needs a fairly fast CPU, good memory throughput, and ideally Vulkan drivers for your GPU. This implies a fairly newish computer with a discrete graphics card. I hope that the system requirements will go down over time as I incorporate more optimizations, but there is a limit to how fast MartyPC will ever be due to its emphasis on clarity and accuracy.

### What machine should I use for MartyPC?

* I'd recommend in general using the IBM 5160 (IBM XT) machine type. From an emulation perspective, the 5150 and 5160 are nearly identical, with the differences in circuitry on the motherboard only causing the most infinitesimal timing differences. If there is software that will only run on a 5150 and not a 5160 I am not aware of it. The 5160 BIOS is much improved, and the latest 5160 BIOS will boot much faster on MartyPC due to special handling of the memory test.

### Don't 8088MPH and Area5150 require a 5150?

* No, both will run fine on an IBM 5160 XT machine, and in fact I did all my debugging for those demos while running the 5160 machine.

### Which BIOS should I use?

* The included GLaBIOS generally works well. If you're interested in authenticity though, I recommend using the latest 1986 XT BIOS. See the [ROMs](https://github.com/dbalsom/martypc/wiki/ROMs) page for more info.

### What version of DOS should I use?

* The included FreeDOS is not ideal, but it's the only free option for distribution. FreeDOS has worse compatibility and higher memory usage than a period-accurate OS.
* It's tempting to load up MS-DOS 6.22, and it will work, although you will have slightly less RAM available than other options. For the 5150 and 5160, I would generally recommend MS-DOS 3.30, although you will want to supplement it with a nice text editor program. I generally use the one built into Norton Commander. Avoid MS-DOS 4, it was considered bad, even back in the day. 

### I'm having trouble with the mouse / mouse drivers won't load / mouse only works in Windows.

* Most DOS programs required a mouse driver to be loaded to enable use of a mouse. 
* Operating systems shells like GeoWorks and Windows included their own mouse driver.
* Newer versions of ctmouse are not compatible with the 8088 or CGA. An old copy of the Microsoft mouse drivers is ideal. If I can find an older version of ctmouse that works well with MartyPC I will bundle it with the distribution.
* If the mouse cursor feels off, I apologize. There's no standard way to really map host mouse movement to virtual mouse movement, and there is certainly room for improvement here.

## Linux Issues

### The cursor doesn't change when moving into the window.

* MartyPC - or more specifically the windowing toolkit it was built on - needs to know about your system's installed icon theme. You can specify the theme to use by setting the environment variable XCURSOR_THEME.
* To tell what theme you are using, you can install 'gnome-tweaks' via your package manager. 
  * On Ubuntu 23, the cursor theme is `Yaru`. On many other systems, the default is `Adwaita`.
* Why do you have to set this manually?
  * I have no idea.

## Specific Title Issues

### Infocom titles don't display correctly!

* Make sure you have either ANSI.SYS or NANSI.SYS (if using FreeDOS) loaded in the DEVICE line of your CONFIG.SYS. 

### 3-DEMON sprites are corrupt!

* This is likely a BIOS compatibility issue, if you are not using the included GLaBIOS or an IBM BIOS. The game failed to save its registers when calling an interrupt routine, and so relies on specific BIOS behavior not to trample them.



