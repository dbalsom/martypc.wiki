# ROMS

## Why do we need ROMs anyway?

On the PC, at least, a ROM file typically represents code stored on a chip socketed onto a hardware component, whether it was the motherboard or an expansion card. The main system ROM or ROMs comprise the system's BIOS (Basic Input/Output Set), which is basically the low-level operating system of the PC. The BIOS is responsible for testing and initializing the system hardware, expansion cards, and ultimately booting from a floppy or hard disk. At a bare minimum, you need a BIOS ROM for the system to do anything useful.

Since MartyPC is a low-level emulator, it doesn't attempt to implement functionality the BIOS performs - therefore, you need to provide an appropriate BIOS for MartyPC to use.

## Why not include ROMs with your emulator?

Basically, because I don't have permission. IBM is still in business; their copyright to the original BIOS ROMs on the PC is still in effect. It's doubtful that IBM cares about 40-year old systems software, but I am still respecting their copyright.

## But other emulators include ROMs...

Yes, that's true. Respected emulators like Hampa Hug's [PCE](http://www.hampa.ch/pce/) include IBM's ROMs in their distribution, and the popular PC emulator 86Box even maintains a repository of ROMs [right on their Github](https://github.com/86Box/). [PCjs](https://www.pcjs.org/) has long hosted old IBM and Microsoft software online. And well respected information archives like [minuszerodegrees.net](https://www.minuszerodegrees.net/) maintain ROM files for historical and repair/recovery of retro hardware. There's good reason for this - ROM chips can go bad; without backups of the ROM images a lot of old hardware might otherwise be unrepairable. There comes a certain age where the historical value of preserving - and sharing - hardware and software becomes more valuable than following the letter of the law. 

So why do I make my users jump through hoops? Distribution of ROMs is a touchy subject in the emulator development community, but it's generally frowned upon to request or provide ROMs on development forums and chat rooms. This is perhaps more understandable on console systems where a ROM typically represents a commercial video game, but I'm following the same protocol.

There's of course a huge ethical difference between using a 40 year old system ROM to experience what a retro computer was like, vs pirating the latest Nintendo Switch game for use on [Yuzu](https://github.com/yuzu-emu/yuzu). But legally, there's not much distinction. In the former case, however, the damages could be provably be $0, so that's why no lawyers get involved.

Still, the fact that others are happily hosting ROMs is just another reason I don't need to get involved. You know where to find them; if you didn't notice, I just provided all the links you need.

## Okay, just tell me what ROMs I need.

First of all - you may not need any! MartyPC includes an open-source BIOS, [GLaBIOS](https://glabios.org/), that will allow you to start an IBM PC 5150 or XT 5160 machine, run software from a floppy and use a CGA card.  You only really need an IBM system ROM if you want that authentic, nostalgic experience. 

More advanced features such as hard disk support, EGA and VGA will require a the original manufacturer ROM that was present on the respective expansion card. 

## Using ROMs with MartyPC

The easiest thing to do is find a collection of ROMs for the IBM PC and XT and just dump them all into MartyPC's /roms/ folder, and don't worry about what is what. Names aren't important - MartyPC checks the files by hash. MartyPC will pick the best useable set by a priority set in the ROM database - typically, the latest BIOS released will be preferred.

But if you want to specifically controller which ROM set you are using, here's the details:

### IBM PC 5150 ROMS




One of the following main system BIOS files:
```
    BIOS_IBM5150_27OCT82_1501476_U33.BIN **** preferred ****
    8,192 bytes
    md5sum: f453eb2df6daf21ec644d33663d85434
```
-- or --
```
    BIOS_IBM5150_19OCT81_5700671_U33.BIN
    8,192 bytes
    md5sum: 6a1ed4e3f500d785a01ff4d3e000d79c
```
-- or --
```
    BIOS_IBM5150_24APR81_5700051_U33.BIN
    8,192 bytes
    md5sum: 6338a9808445de12109a2389b71ee2eb
```
Optionally, also include one of the BASIC ROMS:
```
    basic_v1.rom
    32,768 bytes
    md5sum: 2ad31da203a49b504fad3a34af0c719f
```
-- or --
```
    basic_v101.rom
    32,768 bytes
    md5sum: eb28f0e8d3f641f2b58a3677b3b998cc
```

## IBM XT 5160 ROMS

One of the following main system BIOS file sets:
```
    BIOS_5160_09MAY86_U19_62X0819_68X4370_27256_F000.BIN  **** preferred ****
    32,768 bytes
    md5sum: f051b4bbc3b60c3a14df94a0e4ee720f
```

-- and --

```
    BIOS_5160_09MAY86_U18_59X7268_62X0890_27256_F800.BIN  **** preferred ****
    32,768 bytes
    md5sum: 9696472098999c02217bf922786c1f4a
```
-- or --

```
    BIOS_5160_08NOV82_U18_1501512.BIN
    32,768 bytes
    md5sum: 1a2ac1ae0fe0f7783197e78da8b3126c
```
   -- and --
```
    BIOS_5160_08NOV82_U19_5000027_27256.BIN
    32,768 bytes 
    md5sum: e816a89768a1bf4b8d52b454d5c9d1e1
```

Optionally, also include one of the BASIC ROMS:

```
    basic_v1.rom
    32,768 bytes
    md5sum: 2ad31da203a49b504fad3a34af0c719f
```

-- or --

```
    basic_v101.rom
    32,768 bytes
    md5sum: eb28f0e8d3f641f2b58a3677b3b998cc
```

Optionally, an open source BIOS can be used.

If you wish to use a BIOS that MartyPC does not have a built-in definition for, you will need to include it in the `rom-override` section of `martypc.toml`.

If you have more than one valid ROM set in the ROM directory, MartyPC will generally choose the newest compatible ROM set. 

## IBM/Xebec 20MB Fixed Disk Adapter

If you wish to add a hard disk to the IBM XT 5160 machine, you must supply
the following hard disk controller BIOS:

```
    IBM_XEBEC_62X0822_1985.BIN
    4,096 bytes
    md5sum: 66631d1a095d8d0d54cc917fbdece684
``` 
