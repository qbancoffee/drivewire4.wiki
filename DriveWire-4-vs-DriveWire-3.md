# DriveWire 4 vs DriveWire 3

## Overview
**DriveWire** allows Tandy Color Computer (CoCo), Dragon, and compatible systems to access virtual disk drives and other host-side services over a serial or TCP link.

- **DriveWire 3 (DW3):** The original, now open-source implementation of the DriveWire protocol.  
- **DriveWire 4 (DW4):** A newer, Java-based, cross-platform evolution that extends DW3 while remaining fully compatible.

> **DW4 is a drop-in replacement** for DW3 in most cases.

---

## Key Differences

| Feature | DriveWire 3 | DriveWire 4 |
|----------|--------------|--------------|
| **Host Platforms** | Cross-platform | Cross-platform (Java-based) |
| **Protocol Support** | Core DW3 protocol | Adds multi-instance and TCP/network support |
| **Disk Handling** | Virtual “hard drive” with up to 256 disk images | Adds 1:1 image-to-drive mode, flexible mounting, easier management |
| **File Access** | Local disk images only | Supports HTTP, FTP, WebDAV, ZIP, and remote mounting |
| **Extra Services** | Disk + serial | Adds printer, MIDI, and web interfaces |
| **Open Source** | Yes | Yes — actively maintained on GitHub |

---

## Summary
DW4 preserves full DW3 compatibility while expanding functionality: 
- Easier image management  
- Networked and remote disk access  
- Extra I/O (printing, MIDI, web)  

Both are open-source, and **DW4 is a "modern", feature-rich continuation**.

---

## References

- [DriveWire 3 Specification (Cloud-9 PDF)](http://www.cloud9tech.com/Cloud-9/Support/DriveWire%203%20Specification.pdf) 
- [DriveWire 4 Specification](https://github.com/boisy/DriveWire/wiki/DriveWire-Specification) 
- [DriveWire 4 Project (GitHub — Active Development)](https://github.com/qbancoffee/drivewire4)  
- [DriveWire 4 Project (SourceForge — Historical)](https://sourceforge.net/p/drivewireserver/wiki/Using_DriveWire/)  
- [Cocopedia: Getting Started with DriveWire](https://www.cocopedia.com/wiki/index.php/Getting_Started_with_DriveWire)  
- [World of Dragon: DriveWire Overview](https://archive.worldofdragon.org/index.php?title=DriveWire)

---

*Last updated: November 2025*
