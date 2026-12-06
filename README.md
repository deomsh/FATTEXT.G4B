## FATTEXT.G4B v2.0 (20261206)
<pre><code>Highlights:
- Opening of existing text-files from command-line
- Opening of text-files from menu
- History of opened files included - max 9 files
- Saving of text files to FAT devices
- Save As available, not existing path created
- File/ Folder browser included
- Backup As of text files, different name possible, inside editor original name unchanged
- Backup of original files before editing/ saving on device (fd99)
- Numbered lines, max 9999 lines - restart numbering above
- Goto line number available (full numbering)
- Write/ Add/ Insert/ Edit single lines (max 510 chars)
- Edit: auto-split lines from 470 chars and above
- Join lines (backwards)
- Display lines up to 1554 chars, message otherwise
- Copy/ Cut/ Paste/ Delete line, Selected multiple lines too
- Full grub4dos' History Buffer available
- Original line copied to History Buffer if Edit/ Copy/ Cut a single line (up to 3x510 chars)
- Find string in text file, max 80 chars
- Goto Next found string, number of 'next' displayed
- Replace/ Delete found string
- Convert text file type to MS-DOS (default), Unix or (old) Mac
- Change color: 28 presets available - original color restored after closing
- Change graphicsmode (640x480 only, 25 lines used) - original color/ graphicsmode restored after closing
- Saving of configuration and file-history to FATTEXT.DAT
- Inline help and menu specific Help pages
- Usual keybard shortcuts available
- Repair of text files with 'mixed' End Of Line markers possible
- Horizontal and vertical TAB's: choice to change to ASCII 0x1A/0x19 inside and change back while saving

Unsupported:
- Files above 1023.5 KB
- Long File Names
- Zero's in file (00) - not supported as End Of Line marker too
- Replace All
- Keeping unsaved files in memory
- grub4dos 4.6a: versions before 20170607 (and all 4.5a-c)
- grub4efi

Function: Write and Edit text-files
          Saving on fat-devices only - Filesize max 1048064 Bytes (MS-DOS type)
          Grubutil 'fat' needed
          Installed memory >256 MB

Use:      FATTEXT.G4B [/MDBASE:address]
          FATTEXT.G4B [/MDBASE:address] [--r] [[DEVICE/]PATH/]FILE
          FATTEXT.G4B /?

Switches: /MDBASE:address => changes start address of memory in use, >= 0x19000 (default), 28416 sectors needed (~14MB)
          --r => read-only

Remarks:  Without device/ path, file on/ from root - '/' not mandatory
          Names 8+3 only only, End Of Line Marker: MS-DOS, Unix or Mac Type
          Settings saved to FATTEXT.DAT, OR some variables not erased after closing
          Zero's in file refused (hex: '00'), warning if detected in file while in memory, backup file if still possible
          Temporary TAB-conversion to 0x1A or 0x19
          Backups found on (fd99), original files in root, last savings in 'LASTSAVE'
          After a crash, copy desired backups from (fd99) with Grubutil 'fat'
          Virtual floppy in use: (fd99), unmapped if exists already!
          Grubutil FAT needed in (bd), (bd)/boot/grub, (bd)/grub, (bd)/g4dll or on root
          Original status of debug, pager, graphicsmode and color restored afterwards
         
Tricks:   Use ArrowUp for editing, all single edited/copied/cut lines in History
          Underscore is placeholder for ONE starting space BEFORE ALL other chars
           spaces in between and after other chars accepted normally
          Replace is active after a Find, to insert new replace-string use Ctrl+R
          To start with color-preset use menu-item Graphics in Main Menu</code></pre>    

### HISTORY
v2.0  
NEW: max filesize raised from 261631 Bytes to 1048064 Bytes (MS-DOS type)  
NEW: switch to View in Main menu after toggle  
NEW: in OPEN/ SAVE (AS) menuitem 'file' allows path and device too  
NEW: paste above active line with Alt+P  
NEW: added Ctrl+D = 0x2004 if Ctrl+Del is not defined  
NEW: full history parsed for gotoline if opening file from command-line  
NEW: over-paste active line with CTRL+P  
CHANGED: with selection + (Ctrl)+C also gotoline SAME as the first selected line, same as not changing active line with (Ctrl)+C for one active line  
CHANGED: with selection + (Ctrl)+X also gotoline before the first selected line, now same as changes (Ctrl)+X for one active line  
FIXED BUG#11: saving empty KB/no space if fat-volume is invalid  
FIXED BUG#10: no FATDEV parsing vol if volname contains exfat  
FIXED BUG#9: VBOX crash with fat mkfs (fd99) - not mapped to memory before!  
FIXED BUG#8: FIND -> extra space after END of phrase, not after part  
FIXED BUG#7: problems with Select & Ctrl+C & View  
FIXED BUG#6: F5 not defined in :keycodes  
FIXED BUG#5: mem-zero's after multiple use of Graphicsmenu + better start after mode G  
BUGFIX: repaired NEXT after use of Ctrl+D(el)  
FIXED BUG4#: selection not updated if active line is last line  
FIXED BUG#3: clipboard not overwritten with whole file after splitting long line  
FIXED BUG#2: restore original graphicsmode after FATTEXT /? or message if grubutil 'fat' not loaded  
FIXED BUG#1: not shortly 'e' on line 3 with edit=W anymore [message too long]  

v1.0  
First published version  

### SCREENSHOTS
<img width="666" height="547" alt="FATTEXT G4B 2 0 version and textstat" src="https://github.com/user-attachments/assets/46b138b0-5a9f-4a62-872e-cd7ef2468606" />



