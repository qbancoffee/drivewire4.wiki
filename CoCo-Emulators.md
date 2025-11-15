## Setting Up DriveWire 4 for Use with an Emulator

Using **DriveWire 4** with an emulator provides a flexible and powerful way to
replicate the complete experience of a Color Computer (CoCo) or other supported
systems without requiring the original hardware. It allows seamless access to
virtual disk drives, printers, and MIDI devices directly through your PC’s file
system and network. With DriveWire’s server mode, you can easily share files,
test software, and simulate peripheral hardware, all while benefiting from the
emulator’s speed, convenience, and modern integration. This makes it ideal for
development, preservation, and hobbyist experimentation offering the best of
both vintage computing and modern usability.


**Step - 1** Launch DriveWire 4

Start the **DriveWire 4** application.

**Step - 2** Open the Simple Configuration Wizard

From the **Config** menu, select **Simple Config Wizard...** to begin the setup process.

<p align="left">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_config_menu_wizard_selection.png" width="600" alt="DriveWire 4 Config Menu Wizard Selection">
</p>

**Step - 3** Begin the Wizard

When the configuration wizard dialog appears, click **Next**.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_wizard_main.png" width="500" alt="DriveWire 4 Wizard Main Screen">
</p>

**Step - 4** Select Device Type

Choose **Emulator or other TCP/IP** from the device selection dialog, then click **Next**.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_wizard_selection.png" width="500" alt="DriveWire 4 Wizard Device Selection">
</p>

**Step - 5** — Configure Server Mode

Select **Use Server Mode (Listen on port:)** and confirm the port number is set to **65504**.  
You may change this to another port if desired. Click **Next** when finished.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_wizard_tcpip_server_mode.png" width="500" alt="DriveWire 4 TCP/IP Server Mode">
</p>

**Step - 6** MIDI Configuration

Choose whether to **Enable virtual MIDI by default**, then click **Next**.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_wizard_midi.png" width="500" alt="DriveWire 4 MIDI Configuration">
</p>

**Step - 7** Printing Options

Select your preferred **default printing option**, then click **Next**.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_wizard_coco_prints.png" width="500" alt="DriveWire 4 Printing Options">
</p>

**Step - 8** Complete the Setup
 
Click **Finish** to complete the setup process.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_wizard_selection_finish.png" width="500" alt="DriveWire 4 Wizard Finish Screen">
</p>

DriveWire 4 is now configured for use with an emulator but in order to use DriveWire 4, at least one disk must be inserted into one of it's virtual drives. [Read here](https://github.com/qbancoffee/drivewire4/wiki/Inserting-Disks#inserting-a-disk) on how to insert a disk and have DriveWire 4 ready for testing.

---
### Configuring XRoar for use with DriveWire 4
Fully configuring XRoar is beyond the scope of this quick start guide. This is written assuming the emulator is already installed and functional. The [XRoar manual](https://www.6809.org.uk/xroar/doc/xroar.shtml) is available online. For this example XRoar will be emulating a Tandy Color Computer 3. 

**Step - 1** Start XRoar

For XRoar to be able to communicate with DriveWire 4 it must be able to load HDB DOS with Becker Port support. Make sure that the file **hdbdw3bck.rom** is located in the **roms** folder in the XRoar home directory for your system or in the current working directory. On my linux computer it is located at **$HOME/.xroar/roms**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/xroar_start.png" width="500">
</p>

**Step - 2**
From the **Hardware** menu select **Cartridge** then select **RS-DOS with becker port**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/xroar_select_becker.png" width="500">
</p>

**Step - 3**

From the **Hardware** menu select **Hard reset**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/xroar_hard_reset.png" width="500">
</p>

After a hard reset, XRoar will load **DISK EXTENDED COLOR BASIC 2.1**  **HDB-DOS 1.4 BECKER COCO 2**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/xroar_hdbdos_becker.png" width="500">
</p>

XRoar is now ready to use DriveWire 4. XRoar will use the default ip address 127.0.0.1 and the default port 65504. If you selected a different port when configuring DriveWire 4 then you will have to adjust XRoar accordingly. Read the [XRoar documentation](https://www.6809.org.uk/xroar/doc/xroar.shtml) on how to use a different port.

---

### Testing XRoar and DriveWire 4

DriveWire 4 and XRoar should both now be configured to communicate with each other via the Becker Port. 

**Step - 1**

From XRoar type the command **DIR** and hit **ENTER**. You should see **ROBOTACK.BIN** listed.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_xroar_talking.png" width="600">
</p>

**Step - 2**

From XRoar type the command **LOADM "ROBOTACK.BIN"** and press **ENTER**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_xroar_loadm.png" width="600">
</p>

**Step - 3**

From XRoar type the command **EXEC** and press **ENTER**. This will start the game.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_xroar_exec.png" width="600">
</p>

The game should now start.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_xroar_roboattack.png" width="600">
</p>

---

### Configuring OVCC for use with DriveWire 4
Fully configuring OVCC is beyond the scope of this quick start guide. This is written assuming the emulator is already installed and functional. OVCC does not have a user guide but the [VCC user guide](https://github.com/VCCE/VCC/wiki/UserGuide) is available online. 

**Step - 1** 

Start OVCC

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_main.png" width="500">
</p>

**Step - 2**

From the **Hardware** menu select **Cartridge** then select **Load Cart** and click Insert. Find and select **libmpi.so** to emulate an MPI.
<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_load_cart.png" width="500">
</p>

**Step - 3**

From the **Cartridge** menu select **MPI Slot 4** Find and select **libbecker.so** in order to load the Becker port. 

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_insert_becker.png" width="500">
</p>

**Step - 4**

From the **Cartridge** menu select **Config DW Server**.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_config_dw_server.png" width="500">
</p>

---

**Step - 5**

Set the Server Address to **127.0.0.1** and set the Sever Port to **65504**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_dw_server_ip_port.png" width="500">
</p>

---

**Step - 6**

From the **Cartridge port** select **MPI Config**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_mpi_config_select.png" width="500">
</p>

**Step - 7**

Make sure **Slot Select** is set to **1** and click on  **OK**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_mpi_config_slot_select.png" width="500">
</p>

**Step - 8**

From the **Cartridge** menu select **MPI Slot 1** and click Insert. Find and select **libfd502.so** in order to emulate a floppy disk controller in slot 1.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_mpi_slot1_floppy.png" width="500">
</p>

**Step - 9**

From the **Cartridge** menu select **FD-502 Config** 

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_mpi_fd-502_config.png" width="500">
</p>

**Step - 10**

Select Under **DOS Image** select **External Rom Image** in order to load a ROM of a DOS Image. At the bottom of the dialog click on **Browse** , find and select **hdbdw3bck.rom** and click on ok.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_mpi_fd-502_config_select_rom.png" width="500">
</p>

**Step - 11**

OVCC is now ready to use DriveWire 4. OVCC will use the default ip address 127.0.0.1 and the default port 65504. If you selected a different port when configuring DriveWire 4 then you will have to adjust OVCC accordingly. Read the [VCC User Guide](https://github.com/VCCE/VCC/wiki/UserGuide) for additional information. To test OVCC, make sure DriveWire 4 is started and a disk inserted into drive 0. From the **File** menu click on **Hard Reset** 

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_hard_reset.png" width="500">
</p>


**Step - 11**

After a hard reset, OVCC will load **DISK EXTENDED COLOR BASIC 2.1**  **HDB-DOS 1.4 BECKER COCO 2**


<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_hdb-dos.png" width="600">
</p>


### Testing OVCC and DriveWire 4

DriveWire 4 and OVCC should both now be configured to communicate with each other via the Becker Port. 

**Step - 1**

From OVCC type the command **DIR** and hit **ENTER**. You should see **ROBOTACK.BIN** listed.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_talking.png" width="600">
</p>

**Step - 2**

From OVCC type the command **LOADM "ROBOTACK.BIN"** and press **ENTER**

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_loadm.png" width="600">
</p>

**Step - 3**

From OVCC type the command **EXEC** and press **ENTER**. This will start the game.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_exec.png" width="600">
</p>

The game should now start.

<p align="center">
  <img src="https://github.com/qbancoffee/drivewire4/blob/main/images/drivewire4_ovcc_roboattack_loaded.png" width="600">
</p>
