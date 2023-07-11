
# MartyPC User Guide

Thank you for checking out MartyPC! Documentation will be a little threadbare
initially, but here are some basic instructions and tips.

## Current Release Notes

The current release version of MartyPC is **0.1.3**. 
This version of MartyPC supports CGA only. EGA/VGA support is in active development.

## Configuring MartyPC

MartyPC reads the file `martypc.toml` to determine its configuration. [TOML](https://toml.io/en/) is similar to .INI files you may already be familiar with, but far more capable. You can edit it with any text editor, such as notepad. The configuration file contains many comments explaining the various options. Please be aware that some options may be experimental or disabled.

Some options you may want to change:

You can choose the model of emulated PC:
`model = "IBM_XT_5160"`

I recommend the XT model type, unless you are just curious about the 5150 for historical reasons.

If you've added the appropriate ROM, you can enable hard disk support:
`hdc = "Xebec"`

Once you have created a VHD in MartyPC, you will likely want to load it by default:
`drive0 = "my_hard_drive.vhd"`

## Running MartyPC

MartyPC by default is a GUI application, but it will print some messages on the 
command line which may be useful.

**If MartyPC doesn't appear to run or it closes immediately, run it from the command**
**line so you can view any error messages that might be output.**

MartyPC's graphical display and GUI is hardware accelerated. It may have poor performance when run
remotely via RDP, under virtualization such as VMWare Workstation or VirtualBox, or using a low-powered integrated adapter. The Performance view in the Emulator menu can tell you if you are running less than 60fps or if the emulated CPU is running less than 4.77Mhz. Please include a screenshot of the Performance window if you open any issues related to performance of the emulator.

## ROMS

MartyPC requires some ROMs for full functionality - please see the [ROMS section](https://github.com/dbalsom/martypc/wiki/ROMs) for more information about what is required. 

An open-source XT BIOS, [GLaBIOS](https://glabios.org/) is provided with the distribution, so you don't need to hunt anything down for basic functionality. This BIOS is very compatible with legacy hardware and software, but you may wish to substitute an authentic IBM BIOS for that nostalgic experience.

Separate, original IBM ROMs are required for hard disk, EGA or VGA support.

## Hard Disks

You must add the Xebec adapter ROM to be able to use a hard disk. If you select
the Xebec hard disk controller type in the configuration file and do not have
the corresponding ROM, MartyPC will not launch.

MartyPC uses VHD (Virtual Hard Disk) files for its hard disk images. Due to the specific drive types required by the emulated hard disk controller, you must create a VHD compatible with MartyPC from the Media menu. Only one size is currently supported; just give it a name and it will be created in the 'hdd' directory. 

Once you've created a VHD and mounted it, you'll need to partition the drive
and format it. The easiest way to do this is to run one of the DOS distribution
setup programs which can handle this for you. For more information on partitioning drives in DOS, you may wish to Google [DOS FDISK usage](https://www.google.com/search?q=DOS+fdisk+usage) or such, eventually I plan to create a short guide on the process.

To specify a hard disk to load by default, you'll need to edit `martypc.toml` 
and change the `drive0` option.

**You cannot change VHDs while the machine is powered on.** Power the machine off first and the menu option to change disks will be enabled.
This is to protect against VHD corruption.

## Floppy Disks

MartyPC supports floppy raw sector images. These typically have an extension of 
.IMG or .IMA or .DSK. 

Reading of up to 1.44MB floppy images is possible. The original PC/XT hardware
only supported 360K/720K floppies, and only the 1986 BIOS revision of the XT
supported the latter.  

You will find that if you format a disk, the resulting capacity will be 360k.
I would recommend creating formatted diskettes using an external tool such as
[WinImage](https://www.winimage.com/download.htm).

This will be addressed in a future release, but on an XT machine without an
alternate BIOS you will only ever be able to format 720k diskettes.

## DOS

MartyPC includes FreeDOS 1.3 just so you can have something to boot to right
out of the box - however, this version of DOS has high memory usage and some
programs and games may not run. You'll need to track down an earlier version of
DOS. (I recommend 3.3 for machines of this era)

## Keyboard controls

During single-stepping, F10 will step over and F11 will step into the next instruction. While stepping over, MartyPC may give up and breakpoint in an arbitrary location if the stepped-over instruction does not return within a certain cycle limit.

Due to a quirk of EGUI, you must have keyboard focus in any one of the input boxes in 
the GUI for your keys to be recognized by the debugger and not the guest 
machine. It doesn't matter which input box you use, F10 and F11 will be 
recognized globally as step and step over. This is a bit awkward, but it is tricky sharing the same keyboard with both the guest PC and user interface.

Control-F10 will capture the mouse. Press Control-F10 again to release the mouse cursor. 

## FAQ

### Q: I have a DOS program 'frodo.com', how do I run it?

* You'll need to copy the file into a floppy disk image using a tool such as [WinImage](https://www.winimage.com/download.htm), then load the floppy disk into the drive and either run the file from A: or copy it to your hard drive. Alternatively, on Windows, you can mount your hard disk if you have one 
 as a drive letter and copy files into it. Eventually, I would like to build a better solution for this into MartyPC, but for now it you must work with disk images.

### Q: What about Mac and Linux builds?

* These are a little trickier to package than a Windows build. On Mac, I need to build an App bundle that you can drag into the Applications folder, and make sure that MartyPC is directed to the right location to find its files, configuration and ROMs. On Linux, software is typically packaged in a specific way per distribution. Distributing 3rd party software in a portable way can be done through technologies like AppImage or Flatpak. I am a bit of a newbie in regards to packaging for both of these platforms; please be patient while I figure things out (or send me a pull request!). In the meantime, you can build from source on either platform. I do development testing on my M1 Macbook Air, and MartyPC runs great.

### Q: Can I use my hard disk image from PCem/86Box?

* Unlikely, unless it is the same exact geometry that MartyPC requires and in VHD format. However, you can mount MartyPC's VHD files in 86Box as drive D:, and copy any files you want over.

### Q: Why cant I select a hard disk image?

* Make sure that the Machine is powered off from the Machine menu. You wouldn't plug or unplug your hard drive while your computer was on, would you?

### Q: I got an error on screen that the CPU halted.

* Turbo mode can cause this in rare situations. If the system halted during boot, and you have turbo enabled, you just need to reboot again. The IBM PC/XT did not actually have a Turbo button and some of the self-check tests are CPU speed dependent, so may fail with a faster CPU. If you experienced a halt during operation and you were not booting or rebooting the system, please open an issue and describe what you were doing so I can investigate.

### Q: I'm running the 8088MPH demo, but it doesn't look right / the 1024 color trick doesn't work.

* This demo requires the use of a Composite monitor. Select Composite Monitor from Options -> Display.

### Q: Text is illegible when using a Composite Monitor.

* This is expected, in an 80 column text mode (default). This is part of the reason that PCs had a '40 column' text mode, so you could actually read it. There was a DIP switch on the IBM PC that could control whether the PC booted into 40 column or 80 column mode by default, and you were probably expected to set it to 40 column mode if you had such a monitor. You can enter 40 column mode by typing `mode 40` at the command prompt.