# Configuring DriveWire 4 for Use With a CoCo Over a Serial Port (Windows)

These instructions describe how to configure DriveWire 4 to communicate with a Tandy/Radio Shack Color Computer 3 using a standard serial connection on Windows 10 or Windows 11. These instructions should work with a CoCo 1 or a CoCo 2

## Prerequisites
- DriveWire 4 installed and working on Windows  
- A functioning USB-to-Serial adapter or real serial port  
- A physical CoCo 3 with a DriveWire-compatible serial cable  
- The correct COM port visible in Windows Device Manager  

---

## Configuration Steps

### 1. Launch DriveWire 4
Open DriveWire 4 using the Start Menu shortcut or the installed desktop icon.

### 2. Open the Simple Configuration Wizard
1. In the menu bar, click **Config**.  
2. Select **Simple Config Wizard**.  
3. A **Welcome** dialog appears — click **Next**.

---

### 3. Select the Device Type
1. On the *Select Device Type* screen, choose **CoCo 3** (click the CoCo 3 image).  
2. Click **Next**.

---

### 4. Choose a Serial Port
DriveWire 4 scans the system and lists all available USB/serial ports.

- Ports that are available will show a **green check mark**.
- Select the COM port your CoCo is connected to.
- Click **Next**.

At this point you may:
- Click **Finish** to accept all defaults, **or**
- Click **Next** to customize additional options.

The remaining steps apply if you choose **Next**.

---

### 5. Set Serial Parameters (Optional)
A *Choose Serial Parameters* dialog appears.

Here you may configure:
- Baud rate  
- Parity  
- Stop bits  
- Flow control  

**Recommendation:** Leave the defaults unless you have a specific reason to change them.

Click **Next**.

---

### 6. Configure Virtual MIDI Support (Optional)
A dialog appears offering:
- **Yes** — Enable DriveWire virtual MIDI  
- **No** — Disable MIDI support  

Choose your preference and click **Next**.

**Note:** MIDI support requires restarting DriveWire 4 after the wizard completes.

---

### 7. Configure Printer Options (Optional)
The *Printer Options* dialog offers two modes:
- **Text Mode** — Basic plain-text output  
- **FX-80 Mode** — Emulated Epson FX-80 dot-matrix printer output (image files)

Choose one and click **Next**.

---

### 8. Complete the Configuration
The *Configuration Complete* dialog appears.

Click **Next** to finalize your setup.

DriveWire 4 is now configured for serial communication with your CoCo 3.

---

## Final Step: Restart DriveWire (If MIDI Was Enabled)
If you enabled virtual MIDI support, close and restart DriveWire 4 for MIDI functionality to become active.

---

### DriveWire 4 is Ready
Your system is now configured and ready to communicate with the CoCo 3 over a serial link. You can mount disks, use HDB-DOS, employ virtual printers, or use advanced features such as MIDI and networking depending on your setup.

