Note: This section was copied from the [original sourceforge wiki](https://sourceforge.net/p/drivewireserver/wiki/The_%27dw%27_commands/)
# DriveWire `dw` Commands

## Usage
`dw [command]`

The `dw` commands allow you to control and configure the DriveWire server.  
Commands can be sent via the `dw` utility in OS9 or the DriveWire User Interface graphical tool.

All commands may be abbreviated to their shortest unique form.  
For help on any `dw` command, enter the portion you know followed by `?`.

**Examples:**
- `dw disk ?` — show help for 'dw disk'
- `dw d sh` — abbreviated form of 'dw disk show'

---

## dw disk
`dw disk [command]` — Manage DriveWire virtual drives.

### dw disk show
`dw disk show [{# | all | dset [#]}]` — Show current disk/set details.

**Examples:**
- `dw disk sh` — show overview of currently loaded drives  
- `dw disk sh 0` — show details about disk in drive 0  
- `dw disk sh all` — show all available disksets  
- `dw disk sh myset` — show overview of diskset 'myset'  
- `dw disk sh myset 0` — show details about disk 0 in 'myset'

### dw disk eject
`dw disk eject [dset] {# | all}` — Eject disk from drive # or remove definitions.

**Examples:**
- `dw disk eject 1` — eject disk from virtual drive 1  
- `dw disk eject myset 1` — remove disk definition 1 from set myset  
- `dw disk eject all` — unload all virtual drives  
- `dw d e myset all` — clear all definitions from diskset 'myset'

### dw disk insert
`dw disk insert [dset] # path` — Load disk into drive # or add to diskset.

**Examples:**
- `dw disk insert 0 C:\cocodisks\mydisk.dsk`  
- `dw d i myset 5 ftp://site.com/nitros9.dsk`

### dw disk reload
`dw disk reload {# | all}` — Reload disk in drive #.

**Example:**
- `dw d reload 5`

### dw disk write
`dw disk write {# [path] | dset [dset]}` — Write disk images or disksets.

**Examples:**
- `dw disk write 9` — write buffer for drive 9 to the source path  
- `dw d w 9 /home/coco/backup1.dsk` — write drive 9 buffer to alternate path  
- `dw disk write myset` — write current drives to diskset myset  
- `dw disk write myset newset` — copy definitions from myset to newset

### dw disk create
`dw disk create {# path | dset}` — Create new disk image or diskset.

**Examples:**
- `dw disk create mynewset` — create new diskset 'mynewset'  
- `dw d c 0 C:\coco\newdisk.dsk` — create new .dsk in drive 0

### dw disk set
`dw disk set {dset [#] | #} param [val]` — Set disk/diskset parameters.

**Examples:**
- `dw d set 1 writeprotect true`  
- `dw d set myset SaveChanges false`  
- `dw d set myset 1 sizelimit`

---

## dw port
- `dw port show` — show current port status  
- `dw port close #` — force port # to close

---

## dw net
- `dw net show`  
- `dw net close #`

---

## dw server
- `dw server show` — show server status  
- `dw server show threads` — show server threads  
- `dw server show handlers` — show server handler instances  
- `dw server show config` — show server-level configuration  
- `dw server dir [filepath]` — show directory on server  
- `dw server list [filepath]` — list files on server  
- `dw server makepass [text]` — return encrypted form of text

---

## dw config
- `dw config show` — show current configuration  
- `dw config show [key]` — show current value for key  
- `dw config set [key] [value]` — set config item key = value  
- `dw config save` — save current configuration to disk  
- `dw config load` — load configuration from disk

---

## dw log
- `dw log show` — show last 20 log lines  
- `dw log show #` — show last # log lines

---

## dw midi
- `dw midi show` — show MIDI status  
- `dw midi output #` — set MIDI output to device #  
- `dw midi synth show` — show internal synth status  
- `dw midi synth show channels` — show internal synth channel status  
- `dw midi synth show instr` — show available instruments  
- `dw midi synth show profiles` — show sound translation profiles  
- `dw midi synth bank [filepath]` — load soundbank file  
- `dw midi synth profile [name]` — load sound translation profile  
- `dw midi synth instr lock` — toggle instrument lock (ignore program changes)  
- `dw midi synth instr [#x] [#y]` — set channel X to instrument Y
