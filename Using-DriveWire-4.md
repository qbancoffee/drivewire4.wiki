Note: This was copied from the [original sourceforge wiki](https://sourceforge.net/p/drivewireserver/wiki/Using_DriveWire/) and slightly modified.
# Using DriveWire

## Introduction
DriveWire provides many services to your CoCo, including disk drives that can mount disk image files, serial ports for internet communication, a real-time clock, MIDI, and printing support.

## Instances
The DriveWire server can provide multiple instances. Each instance supports one CoCo via one connection, such as a serial link or TCP/IP connection. A single server can run multiple instances simultaneously. Each instance has its own set of virtual disks, ports, etc. Instances can be started and stopped using `dw` commands or the Instance Manager in the DW4UI.

## Disk Buffers
When you insert a disk into a DriveWire drive, the contents of the source image are read into a **buffer**. All reads and writes from the CoCo operate on this buffer, not directly on the source image. DriveWire will periodically write changes back to the source in some situations. For remote or non-random-access sources (e.g., HTTP, FTP), you may need to use `dw disk write` or the GUI “Write to…” feature to save changes.

## The `dw` Command
The `dw` utility runs in OS-9 (e.g., NitrOS-9 disks for DriveWire). All subcommands and options provide full control over DriveWire. You can also issue any `dw` command from the DW4UI GUI command box.

- Commands may be abbreviated to their shortest unique form.
- For help: `dw` (lists top-level commands), `dw <sub> ?` (help for a sub-command)

## HDBDOSMode
HDBDOS allows access to DriveWire disks under DECB.

- In DriveWire 3, disks 0–3 acted as a “virtual hard drive” with up to 256 floppy images.
- DriveWire 4 defaults to that behavior.

To enable 1-to-1 image-to-drive mapping: `<HDBDOSMode>true</HDBDOSMode>`

### Copying disks between real floppies and DriveWire disks
With HDBDOSMode on:

`BACKUP 0 To 4  # copy from real floppy (drive 0) to DW4 drive 4`  
`BACKUP 4 To 0  # copy from DW4 drive 4 to real floppy (drive 0)`

### Using DW3-style multi-image files
- You can continue using large `.dsk` files containing multiple floppy images.
- With HDBDOSMode, you can mix single-disk and multi-disk images, and copy between them.
- Use the sector offset setting to map individual disks within multi-image files to drives.

Example: Two files `multiA.dsk` and `multiB.dsk`, copy from disk #10 in `multiA` to disk #20 in `multiB`.

## Use with CoCoBoot
Specific options in `config.xml` under `<Instance>`:

`<NamedObjectDir>E:\cocodisks\named</NamedObjectDir>`  
`<NamedObjectSyncFromSource>true</NamedObjectSyncFromSource>`  
`<CommandShortHelp>false</CommandShortHelp>`  
`<DiskPadPartialSectors>true</DiskPadPartialSectors>`

## Paths
DriveWire 4 uses Apache Commons VFS libraries for disk images. You can load/save images from:

- HTTP, FTP, SFTP, CIFS, WebDAV
- ZIP, gzip, tar, and other archives

Paths use URI syntax; replace `!` with `*` inside archives to avoid conflicts.

Examples:  
`dw disk insert 3 tgz:http://aaronwolfe.com/coco/dw4_beta_1.3.tar.gz*/dw4beta/disks/extras.dsk`  
`dw disk write 3 ftp://maltedmedia.com/incoming/test_please_delete.dsk`

You can use `dw server list` or `dw server dir` to explore remote files.

## Ports
DriveWire 4 allows multiple TCP ports. Avoid using ports <1024 unless necessary.

### Server Ports
- `UIPort` (default 6800) for UI clients: `<UIEnabled>true</UIEnabled> <UIPort>6800</UIPort>`

### Instance Ports
#### TCPDevicePort
Used when instance type is `tcp`: `<DeviceType>tcp</DeviceType> <TCPDevicePort>6799</TCPDevicePort>`

#### TCPClientPort
Used when instance type is `tcpclient`: `<DeviceType>tcpclient</DeviceType> <TCPClientPort>10001</TCPClientPort> <TCPClientHost>some.host.com</TCPClientHost>`

#### TermPort
Used for headless NitrOS-9 disks (telnet access): `<TermPort>6801</TermPort>`

### inetd
Define services in `SYS/inetd.conf`:  
`port,program,parameters`  

Optional flags:  
- `telnet` — handle telnet control characters  
- `banner` — show a banner before connection  
- `protect` — use IP/geolocation banning

## Printing
Example configuration in `config.xml`:

`<Printer category="printing">`  
`  <Driver list="TEXT,FX80" type="list">FX80</Driver>`  
`  <OutputDir type="directory"/>`  
`  <OutputFile type="file"/>`  
`  <FlushCommand type="string"/>`  
`  <CharacterFile type="file">default.chars</CharacterFile>`  
`  <Columns max="132" min="1" type="int">80</Columns>`  
`  <Lines max="132" min="1" type="int">66</Lines>`  
`  <DPI max="1200" min="50" type="int">300</DPI>`  
`  <ImageFormat list="JPG,GIF,PNG,BMP" type="list">PNG</ImageFormat>`  
`</Printer>`

- `Driver=TEXT` writes raw CoCo output to file  
- `Driver=FX80` emulates Epson FX-80, produces image files  
- `OutputDir` creates new files per print job/page  
- `FlushCommand` executes a command after printing  
- `Columns`, `Lines`, `DPI`, `ImageFormat` control FX-80 output

## FTDI USB-Serial Adapters
FTDI adapters may be ~20% slower than real serial ports. To improve performance, change the “Receive buffer latency timer” in Windows Device Manager from 16 ms to 4 ms.

*Last updated: November 2025*
