# DriveWire 4 Quick Installation Guide

## Overview
This guide explains how to install **DriveWire 4**, a Java-based server for Tandy Color Computer (CoCo), Dragon, and compatible systems.

> Note: This guide covers installation only. Configuration and usage instructions are in a separate section.

---

## Supported Platforms

DriveWire 4 has been tested and verified on the following operating systems and architectures:

| Operating System | Architecture | Status |
|------------------|---------------|---------|
| Linux | x86_64 | Working |
| Linux (Raspberry Pi / Raspbian) | aarch64 | Working |
| Windows 10 | x86_64 | Working |
| Windows 11 | x86_64 | Working |
| macOS | aarch64 | Working |
| macOS | x86_64 | Untested |

> Note: macOS support is currently disabled due to unresolved **SWT** issues.

---

## Prerequisites

### Hardware and System Requirements
- A compatible host computer running one of the supported operating systems.  
- If connecting to a real CoCo: a working serial port (native or USB-to-serial).  
- If connecting to an emulator: communication is done via the **Becker port**; a physical serial port is not required.

### Software
- DriveWire 4 (available from [GitHub releases](https://github.com/qbancoffee/drivewire4/releases))

> Important: DriveWire 4 does not require system-wide Java.  
> If the included installer is used, a private JRE is copied for DriveWire 4.  
> This JRE is used exclusively for DriveWire 4 and does not interfere with other Java installations.

---

## Installation Instructions

### General Notes
1. Download the latest `.zip` release for your operating system and architecture.  
2. Unzip the files before attempting installation.  
3. Use the installer included in the package to simplify setup.  
   - The installer provides graphical launchers and uninstallers.

---

### Linux (x86_64 / aarch64 / Raspberry Pi)

NOTE: BEFORE STARTING DRIVEWIRE 4 MAKE SURE THE SWT WEBKIT LIBRARY IS INSTALLED. IF YOU START DRIVEWIRE 4 WITHOUT THIS LIBRARY IT WILL CORRUPT THE INSTALLATION AND WILL BEHAVE ABNORMALLY. INSTALLING THE LIBRARY WILL NOT FIX THE INSTALLATION, YOU WILL HAVE TO REINSTALL DRIVEWIRE 4 AGAIN.

on debian based systems like Ubuntu and raspian, you can install it with the following command.

```bash
sudo apt install libswt-webkit-gtk-4-jni
``` 

1. Extract the `.zip` file.  
2. Open a terminal and navigate to the extracted folder.  
3. Make the BASH installer executable:
   ```bash
   chmod +x install_linux
4. Run the BASH installer:
   ```bash
   ./install_linux

The default install directory for DriveWire 4 will be in your home directory in **drive_wire_4_java** however, 
if you wish to install DriveWire 4 in a different location, the installer will take a location as a parameter. For example, if you wanted to install DriveWire 4 in a foldernamed DW4 inside your home directory, you would issue the following.
    ```bash
    ./install_linux $HOME/DW4


### Windows 10 / 11

1. Extract the `.zip` file.
2. Run the included batch file installer from the command prompt or by double clicking on it:
   ```bat
   install_drivewire4.bat

Follow the prompts. After installation, graphical launchers and an uninstaller will be available. You can now launch DriveWire 4 from the Start menu on Windows and from the menu on your particular linux desktop.