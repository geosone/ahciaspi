# AHCIASPI - ASPI manager for ATAPI drives on AHCI and IDE controllers

`AHCIASPI.SYS` is an ASPI manager (device `SCSIMGR$`) for DOS. It makes ATAPI drives - CD/DVD, ZIP, LS-120/LS-240, tape and others - usable for DOS ASPI drivers: the [OpenASPI](https://github.com/geosone/OpenAspi) drivers that come with it, or others such as Adaptec's `ASPICD.SYS`, `ASPIDISK.SYS`, `MKELS120.SYS` or `GUEST.EXE`.

The drives can be connected to:
- an AHCI SATA controller, directly or through a SATA/IDE adapter,
- the classic IDE channels (1F0h, 170h),
- PCI IDE and RAID cards in native mode (SiI0680, Promise, HighPoint, ITE8212, ...),
- any other IDE channel given with `/P:`.

Data moves by DMA: on AHCI always, on IDE channels by bus master DMA (the controller's bus master registers, BAR4) when the BIOS set a DMA mode in the drive. There only reads and writes of whole blocks (`READ(10)`/`(12)`, `READ CD`, `WRITE(10)`/`(12)`) use DMA; other commands, and drives in a PIO mode, use PIO. `/PIO` turns DMA off.

It also offers ATA cartridge drives, on IDE channels and on AHCI ports (through an IDE to SATA adapter). These are plain ATA (not ATAPI) disks with removable media, such as the SyQuest EZ135 and EZFlyer 230. See [ATA cartridge drives](#ata-cartridge-drives).

It also works in the DOS boxes of Windows 3.x, and together with other ASPI managers (USBASPI, [EUSBASPI](https://github.com/geosone/eusbaspi), ASPI8DOS, ...): AHCIASPI chains to a manager loaded before it.

**Status:** first version. Tested in QEMU (AHCI and IDE), 86Box (IDE, ZIP, CD audio) and VirtualBox; not yet on much real hardware. Reports with the output of `DEVICE=AHCIASPI.SYS /V` and `ASPITEST` are welcome.

## Installation

Download the ZIP of the [latest release](https://github.com/geosone/ahciaspi/releases), unpack it to a disk or directory and run `INSTALL.EXE` (the [GeosOne DOS Installer](https://github.com/geosone/gdi)). It copies the files to `C:\OPENASPI` (shared with EUSBASPI and OpenASPI; the installer itself goes to `C:\OPENASPI\AHCIASPI`), adds the driver to `CONFIG.SYS` and can set up the [OpenASPI](https://github.com/geosone/OpenAspi) drivers that come with it, each one an option, loaded after `AHCIASPI.SYS`:

| Option | |
|---|---|
| CD/DVD drives (on) | `ASPICDA.SYS /D:ASPICDA0`; [SHSUCDX](https://github.com/geosone/shsucd) in the place of `MSCDEX` (MS-DOS) or `NWCDEX` (DR-DOS) in `AUTOEXEC.BAT`, with digital CD audio through [VSBHDA](https://github.com/geosone/VSBHDA) (`CDAUDIO.COM`) |
| ZIP, LS-120, LS-240, Clik!, Jaz, SyQuest (on) | `ASPIFDD.SYS` |
| Disks, card readers, USB sticks | `ASPIDSK.SYS` |
| Tape drives | `ASPITAP.SYS`, `TAPECTL.COM` |
| Drive letter tools | `DLMANIPF.SYS`/`.COM` (see below) |
| Windows 3.x (on) | `AHCIVXD.386` (see below) |
| PATH (on) | `C:\OPENASPI` in the `PATH` |

With AHCIASPI already loaded, `ASPISCAN.COM` finds disks and tape drives and preselects their options. OpenASPI and SHSUCD have installers of their own; all of them share `C:\OPENASPI`, so each can be installed alone or together.

**CD-ROM.** The installer takes the CD-ROM extension in this order: `SHSUCDX.COM` of the installation disk, else `SHSUCDX`, `MSCDEX.EXE`, `NWCDEX.EXE` on the computer. An existing `MSCDEX`/`NWCDEX` line keeps its drivers and drive letters, starts SHSUCDX instead (SHSUCDX ignores the MSCDEX options it doesn't have) and gets `/D:ASPICDA0`; `INSTALL /U` puts MSCDEX or NWCDEX back.

**From 0.3:** remove 0.3 first (`INSTALL /U` in `C:\OPENASPI\AHCIASPI`): it loaded Adaptec's `ASPICD.SYS`, `ASPIDISK.SYS` and `MKELS120.SYS`, which use the same drives as the OpenASPI drivers.

`INSTALL /U` in `C:\OPENASPI\AHCIASPI` removes the installation again; `C:\OPENASPI` stays while EUSBASPI or OpenASPI are still there.

By hand, `CONFIG.SYS`:

    DEVICE=C:\OPENASPI\AHCIASPI.SYS
    DEVICE=C:\OPENASPI\ASPICDA.SYS /D:ASPICDA0
    DEVICE=C:\OPENASPI\ASPIFDD.SYS

and `AUTOEXEC.BAT`:

    C:\OPENASPI\SHSUCDX.COM /D:ASPICDA0

(Adaptec's `ASPICD.SYS /D:ASPICD0` with `MSCDEX` works the same way.)

## Windows 3.x: 32-bit disk access (AHCIVXD.386)

`AHCIVXD.386` is an open source "FastDisk" for Windows 3.1x enhanced mode - what WDCTRL (and the Micro House driver for larger disks) did for old IDE disks, for today's hardware:

- SATA disks on AHCI controllers and IDE disks (PCI native and legacy channels),
- LBA48 (any size), DMA (AHCI always; IDE bus master when the BIOS set a DMA mode), else 32-bit PIO,
- registers the BIOS disks 80h-83h with BlockDev, so Windows (paging, 32-bit file access of WfW 3.11, DOS boxes) uses them without the BIOS,
- handles INT 13h of the DOS boxes for these disks, including the extended functions 41h-48h that MS-DOS 7.x uses for LBA/FAT32 partitions (Windows 3.1's Int13 device doesn't know them),
- the BIOS VDS fix for Intel AHCI firmware (see below) for disks still driven by the BIOS.

The installer option adds `device=*int13`, `device=C:\OPENASPI\AHCIVXD.386` and `32BitDiskAccess=on` to `[386Enh]` of `SYSTEM.INI` (and removes `*wdctrl`). Settings in `[AHCIVXD]`: `DMA=0`, `PIO32=0`, `Int13=0`, `BiosFix=0`, `LogPort=233` (debug output to port E9h in QEMU).

How it works: the real mode part reads each BIOS disk's first sector through the BIOS and passes its CRC-32 in the BIOS intra-application area; in `Sys_Critical_Init` the VxD finds the disks on the controllers by it and registers them with BlockDev (as WDCTRL does, the geometry from the BIOS fixed disk tables); in `Device_Init` it asks the BIOS (nested V86 execution) for the geometry and size and hooks INT 13h. Each AHCI command saves and restores the BIOS's port state, so the BIOS (and AHCIASPI in DOS boxes) keep working on the same controller. Written from the documented BlockDev/Int13/VMM interfaces.

**Status:** first version, tested in QEMU with Windows for Workgroups 3.11 (IDE with bus master DMA, AHCI): Windows' BlockDev requests and the DOS boxes' INT 13h (CHS and 41h-48h) run through it, copies are byte-identical. Not yet tested on real hardware.

## BIOS VDS fix (Intel AHCI firmware)

The INT 13h code of Intel AHCI option ROMs uses the Virtual DMA Services of memory managers wrongly: it unlocks a region with the descriptor in DS instead of ES, and puts the descriptor at the start of the EBDA (overwriting e.g. the PS/2 mouse data). This crashes Windows 3.1 enhanced mode and can disturb EMM386. `AHCIASPI.SYS` works around it in DOS - on by default with an Intel AHCI controller, `/BIOSFIX` forces it, `/NOBIOSFIX` turns it off; without ATAPI devices only this part stays resident (as `AHCIFIX$`) - and `AHCIVXD.386` under Windows. Based on [ahcifix.386](https://github.com/PluMGMK/ahcifix.386) and [ahcifixd.sys](https://github.com/PluMGMK/ahcifixd.sys) (MIT) by PluMGMK.

## Switches

    DEVICE=AHCIASPI.SYS [/C:n] [/ID:name] [/M:x] [/PIO] [/RAWINQ] [/T:s]
                        [/Q] [/V] [/NOAHCI] [/NOIDE] [/NOPCI] [/NOATA] [/P:port[,ctl]]

| Switch | |
|---|---|
| `/C:n` | AHCI controller n (0 = first, default) |
| `/ID:name` | ASPI manager name (up to 16 characters, default `AHCIASPI`); `MKELS120.SYS` finds its drive best with `/ID:ATAPIMGR` |
| `/M:x` | register access of the AHCI controller: `I` index/data pair in an I/O BAR, `C` index/data pair in PCI config space, `F` flat real mode (not with EMM386), `B` BIOS INT 15h AH=87h; default: one that works |
| `/PIO` | no DMA |
| `/RAWINQ` | report CD/DVD drives as they answer INQUIRY (default: as SCSI-2 devices, which old CD-ROM drivers need for audio) |
| `/T:s` | command timeout in seconds (default 15) |
| `/Q`, `/V` | quiet, verbose |
| `/NOAHCI`, `/NOIDE` | no AHCI controllers, no IDE channels |
| `/NOPCI` | only the standard IDE channels, no PCI IDE cards |
| `/NOATA` | no ATA cartridge drives, ATAPI devices only |
| `/P:port[,ctl]` | additional IDE channel (hex), control port default port+206h; may be repeated |
| `/BIOSFIX`, `/NOBIOSFIX` | BIOS VDS fix on / off (default: on with an Intel AHCI controller) |

## ATA cartridge drives

A device that rejects IDENTIFY PACKET DEVICE but answers IDENTIFY DEVICE with
the removable bit (word 0 bit 7) becomes a SCSI direct access device. So does
CompactFlash (848Ah). The device can be on an IDE channel or an AHCI port; on
an AHCI port it can be behind an IDE to SATA adapter. An ATA disk without that
bit is a fixed disk and stays with the BIOS. INQUIRY
gives vendor `ATA` and the IDE model as the product
(`SyQuest EZFlyer 230`), so ASPIFDD takes the drive.

SCSI commands are translated to ATA (`src/ata.inc`), polled and addressed by
CHS, since these drives have no LBA. IDE moves their data in PIO. AHCI uses
one FIS per command, with the data in the bounce buffer, 4 sectors per
command:

| SCSI | ATA |
|---|---|
| TEST UNIT READY, READ CAPACITY | VERIFY of sector 0 (no cartridge, cartridge changed) |
| READ, WRITE, WRITE AND VERIFY, VERIFY | READ, WRITE, VERIFY SECTORS |
| START STOP UNIT (eject) | MEDIA EJECT |
| PREVENT ALLOW MEDIUM REMOVAL | DOOR LOCK, DOOR UNLOCK |
| INQUIRY, MODE SENSE, REQUEST SENSE | built from IDENTIFY DEVICE and the last error |
| REASSIGN BLOCKS | SyQuest REASSIGN SECTOR (F8h) in super-user mode |
| SET PROTECTION MODE (Iomega 0Ch), no password | SyQuest WRITE PROTECT (C0h): mode 2 `P`, mode 0 `E` |

REASSIGN BLOCKS follows the SyQuest *SparQ Internal EIDE Technical
Reference* (1997, page 6-45). It takes the short list with 4-byte LBAs and
checks every LBA against the cartridge before anything is sent. Then:

1. FBh with cylinder FFFFh enters super-user mode. The drive aborts this
   by design; only a timeout counts.
2. FBh with cylinder low 0Fh, high F0h confirms it. If the drive aborts
   this, it has no super-user mode, and the answer is ILLEGAL REQUEST,
   invalid opcode.
3. F8h for each LBA.
4. FCh to leave super-user mode, also after a failure.

On other drives F8h is READ NATIVE MAX ADDRESS, so it is sent only after
the drive confirmed step 2. A refused F8h gives MEDIUM ERROR, no defect
spare location (03/32). Only the refusal at step 2 is tested (86Box EZ135:
ILLEGAL REQUEST). Whether the EZ135 or EZFlyer have super-user mode is not
documented. These drives have no format command; SyQuest's own SQATPREP
partitions, writes a FAT, and offers read-only VERIFY and pattern tests.

MODE SENSE takes its WP bit from GET MEDIA STATUS. A drive without that
command aborts it, and the bit stays clear. GET MEDIA STATUS also reports a
media change, and the drive forgets the change once it has reported it, so
MODE SENSE then fails with UNIT ATTENTION.

The ATA error register gives the sense data:

| ATA error | Sense |
|---|---|
| NM | NOT READY, medium not present |
| MC | UNIT ATTENTION, medium changed |
| WP on a write | DATA PROTECT |
| ABRT on an eject | medium removal prevented |
| ABRT on DOOR LOCK or WRITE PROTECT | invalid opcode |

WRITE PROTECT (C0h, SparQ reference page 6-72) sets the write protection
stored on the cartridge. AHCIASPI offers it as Iomega's SET PROTECTION MODE,
so one tool (`ASPICTL PROTECT`) serves ZIP and SyQuest drives. Password modes
are refused. According to SyQuest's utility notes the EZ135 honours only its
write protect tab. 86Box's EZ135 aborts C0h; what a real one answers is not
known, so check with a write after `ASPICTL PROTECT` on that drive.

The geometry is the one the BIOS set, or the default from IDENTIFY, which is
then programmed into the drive. Nothing is retried. A hung IDE drive is not reset, because a channel reset
would also hit the disk beside it. On AHCI, a timeout resets that one port,
as it does for ATAPI devices.

If the BIOS uses the drive as a hard disk (the CMOS type set), DOS has it as
well. GET DISK INFO then reports it as an INT 13h drive with DOS, and
OpenASPI's ASPIFDD takes over the letter DOS has for it (ASPIDSK leaves it
alone). The BIOS disk is found by:
- the EDD 3.0 device path of a SATA disk (controller and port);
- the EDD 1.1 device parameter table of an IDE disk (port, master/slave);
- with EDD but neither, the same size;
- without EDD, the same CHS geometry.

ATAPI drives are matched the same way, by the device path or table only. A
BIOS may also map an ATAPI LS-120 or ZIP as a floppy drive (ReBIOS's
SeaBIOS boots them as A: or B:); the floppy drives (0:410h) are looked at
before the hard disks, so GET DISK INFO reports BIOS drive 00h or 01h. This
needs EDD on the floppy number, which ReBIOS's SeaBIOS gives such a drive.

`/V` shows such a drive as `ATA, BIOS 80h`, or with the BIOS drive of an
ATAPI device. On a channel the BIOS does not
use, such as a tertiary ISA channel with `/P:1E8,3EE`, the drive belongs to
AHCIASPI.

Tested:
- in 86Box with OpenASPI's `tests/dos_86box_syquest.sh`, through ASPIFDD
  and EXFAT.SYS. This needs the SyQuest drives of geosone/86Box `lpt-zip`.
- in QEMU with `tests/dos_ahci_ata.sh`, on an AHCI port. The drive is
  `ide-cf` with the EZFlyer's model and geometry.
  - With SeaBIOS, the drive is BIOS disk 80h.
  - With a SeaBIOS built without AHCI, it is AHCIASPI's.

## DLMANIPF

`DLMANIPF.SYS`/`.COM` are DLMANIP 0.35 beta (Drive Letter Manipulator) by Joe Forster/STA, built from his public domain source with fixes for drives of installable block drivers (`MKELS120.SYS`, `GUEST.EXE`, `ASPIDISK.SYS`), see [tools/dlmanip](tools/dlmanip). Typical use: give an LS-120 drive the letter A: and a ZIP drive B:.

## Building

Linux (or any system with the tools), GNU make:
- [NASM](https://nasm.us) for `AHCIASPI.SYS` and the tools,
- [JWasm](https://github.com/Baron-von-Riedesel/JWasm) for DLMANIPF and AHCIVXD,
- Open Watcom (`wcc386`) and a JWlink with working Windows 3.x VxD output (`LINK=path`, see [jwlink PR #17](https://github.com/Baron-von-Riedesel/jwlink/pull/17)) for AHCIVXD,
- for the package: the [GeosOne DOS Installer](https://github.com/geosone/gdi) 1.14 (`../gdi/build/INSTALL.EXE`, or `make package GDI=path`), the OpenASPI drivers (`make` in [OpenAspi](https://github.com/geosone/OpenAspi): `../OpenAspi/build/dos`, or `OPENASPI=dir`) and SHSUCDX/CDAUDIO (`install/mkpkg.sh` in [shsucd](https://github.com/geosone/shsucd): `../shsucd/build/pkg`, or `SHSUCD=dir`).

| Command | |
|---|---|
| `make` | `build/AHCIASPI.SYS`, `build/ASPITEST.COM`, `build/vxd/AHCIVXD.386` |
| `make dlmanip` | `build/DLMANIPF.SYS`, `build/DLMANIPF.COM` |
| `make package` | `build/pkg/`, `build/ahciaspi.zip` and the disk image `build/AHCIASPI.IMG` (mtools) |

Build with `-DE9LOG` (nasm) to get every ASPI command on the QEMU debug console (`-debugcon file:e9.log`).

## Native C transport

`native/ahci.c` and `native/ide.c` are the AHCI and IDE transports in C for [OpenASPI](https://github.com/geosone/OpenAspi)'s native layer, for 32- and 64-bit systems that drive the controller themselves, such as the GDOS kernel of [GonWare](https://gitea.disconnected-by-peer.at/GonSoft/GonWare). The AHCI transport takes over an AHCI controller (BIOS/OS handoff included) and offers each port with a device as one target: ATA disks through OpenASPI's SCSI/ATA translation with DMA commands, ATAPI devices (also behind IDE to SATA adapters) with the CDB as a packet. The port handling follows `AHCIASPI.SYS`, but the controller stays with the transport instead of going back to the BIOS after each command. It needs a flat address space for the HBA registers and DMA memory.

The IDE transport drives the channels of PCI IDE controllers in legacy or native mode, or channels given by port, as one adapter with targets 0-3 (primary master, primary slave, secondary master, secondary slave): ATA disks through the SCSI/ATA translation with PIO, ATAPI devices with the PACKET protocol of `AHCIASPI.SYS`. It needs only port I/O and also compiles with Open Watcom for 16-bit DOS (`make native-dos-check`).

Both run ATAPI requests through OpenASPI's shared ATAPI handling (6- to 10-byte commands, MODE SENSE, REQUEST SENSE as autosense). Commands are polled.

It builds with CMake as `AHCIASPI::native`, on top of the `OpenASPI::native` target of a parent project or of an OpenASPI checkout next to this one (`OPENASPI_SOURCE_DIR`):

```sh
cmake -S . -B build/native -G Ninja && ninja -C build/native
```

The embedding system provides the host services of `openaspi/native/host.h` and calls `ahciaspi_probe_ahci()` for each controller of PCI class 010601h and `ahciaspi_probe_ide()` for each of class 0101h (or `ahciaspi_probe_ide_ports()` for channels without PCI).

## Tests

`test/install.sh` installs the package (`make package`) in QEMU with MS-DOS 7.1 (`BOOTIMG`, a boot floppy with XMGR, UDVD2 and MSCDEX): an IDE CD with MSCDEX before, an AHCI CD after setup; both get their letters from SHSUCDX, and `INSTALL /U` restores `CONFIG.SYS` and the MSCDEX line.

`test/fastdisk.sh` (AHCIVXD in WfW 3.11, `DISK=ide|ahci`, runs `EXT13.COM` and copies files) and `test/biosfix.sh` (the BIOS VDS fix under EMM386) need the WfW image of EUSBASPI's `test/mkwin311.sh`.

`test/*.sh` run DOS in QEMU, 86Box or with Windows for Workgroups 3.11. They need your own DOS boot disk image and, for some tests, third-party drivers (ASPICD, MKELS120, GUEST, USBASPI, ...) in a directory `ref/`, which is not part of the repository.

## License

GNU General Public License version 2 or (at your option) any later
version, see [LICENSE](LICENSE). DLMANIP source: public domain, Joe
Forster/STA. The installer of the package
([GDI](https://github.com/geosone/gdi)) is under version 3, its text
`GPL3.TXT`.
