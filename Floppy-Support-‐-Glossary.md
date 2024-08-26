## Floppy Terminology

 * Head/Side - Initially, floppy disks were single sided, meaning they possessed a single read/write head that would read the diskette from the bottom side of the disk when inserted. To access the other side of the disk, you had to physically remove the disk and flip it over. On the PC, such drives were quickly replaced with the standard double-sided drive, where the drive had two read/write heads. Head 0 remained the bottom side of the floppy, while Head 1 read the top of the drive.  Both heads move at the same time, so can only be seeked to the same cylinder.

 * Track - Data is organized on a floppy disk in concentric rings, called tracks or cylinders. A standard 360K diskette has 40 tracks, ordered 0-39. A floppy disk drive could seek slightly past the standard track count, to track 40 or even track 41.

 * Cylinder - Usually interchangeable with 'track', a cylinder represents the concept of the logical position of a track on a diskette independent of head/side. Therefore on a double-sided disk, both Track 0, Head 0, and Track 0, Head 1, represent Cylinder 0.  Since both read/write heads move together, we typically describe seeking to a specific cylinder rather than track.

 * Sector - Each track of a diskette is divided into regions where data is stored, like slices of a pie. These regions are called sectors. Different disk formats may encode a different number of sectors per track, with higher-capacity disks squeezing in more sectors. A standard PC floppy sector is 512 bytes in length, although sector sizes could and did vary - commonly seen with copy-protection techniques.

 * Stepping - The read/write heads of a floppy disk are positioned with a stepper motor that moves in short, defined increments when receiving a pulse of voltage. To move a set distance, a calculated number of pulses must be sent to the motor. 

 * Seeking - The act of positioning the read/write head over a specific track (i.e., 'Seeking to Track 4')

 * FM (Frequency Modulation) - A method of encoding data bits on older, 8-inch floppy drives. Largely obsolete.

 * MFM (Modified Frequency Modulation) - The standard way of encoding data bits on a PC floppy disk. MFM encoding stored two bits on the disk for each bit of data. MFM encoding was employed to ensure regular flux transitions occurred on the diskette surface. MFM encoding was more efficient than the older FM encoding, and so PC floppy disks were often referred to as 'double density' disks in contrast to the older, FM-encoded 'single density' disks.

 * Flux - A floppy disk encodes data by means of writing flux transitions to the magnetic medium. A flux transition is a change in direction of the magnetic field lines, detected by the drive's read head. The measured time between transitions is interpreted by the disk controller and encodes one of a few short bit patterns.

## Disk Image Classes

There are generally four classes of floppy disk image, each representing an increasingly low-level representation of a floppy disk. These are:

 * Raw images (IMG) - Raw sector images often have the extension IMG or IMA, but have appeared in some form with a dozen different extension names, or no extension at all. Raw sector images are less a standard file type and more of a convention - they contain no header, footer, or metadata. They simply contain the data from each sector of a disk in dumped in sequential order. The actual format and structure of the disk an IMG file represents can only be guessed by the file size. IMG files are sufficient for representing images of standard, non-protected disk images. IMG files are the basic type of disk image supported by every single PC emulator, but cannot encode non-standard disks. If you have a copy-protected title in IMG format that works - it has been cracked.

 * Sector images - Sector images addressed some of the limitations of raw images. They typically contain a header describing the geometry of the disk, and store the data from each sector accompanied by metadata describing the sector. This allows an emulator to simulate bad sectors, deleted address marks, and other such features. Many sector images were created contemporarily with tools such as TeleDisk, but have largely been replaced with bitstream and flux images in the modern era.
   * Examples of Sector images include TD0, IMD, and PSI.

 * Bitstream images - Bitstream images store the bit-level representation of each track of a disk - for PC disk images, this means an MFM-encoded bitstream. These images are generally the lowest-level format practical to use directly with an emulator. Bitstream images may contain metadata that further describes information not directly encodable in the bitstream itself - such as masks for weak bits or intentional damage to the disk surface. Bitstream images are often produced from processed flux images. 
   * Examples of Bitstream images include HFE, 86F, MFM, and PRI.

 * Flux images - The lowest-level representation of a disk possible, and the ultimate archiving format. Flux images are a recording of the magnetic flux transitions that a drive controller would interpret as bits, and often contain multiple revolutions across the same track, which allows for detection of surface characteristics, aberrations, and allows for correction of corrupted data. A flux image containing multiple revolutions is referred to as 'unsolved'.  The process of combining multiple revolutions into a pristine, single representation of a track is called 'solving' the flux, and the resulting images are 'solved' flux images.
   * Examples of Flux images include Kryoflux, SCP, MFI, and PFI.

