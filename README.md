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
- Saving of configuration, last active line and file-history to FATTEXT.DAT (to variables only if FATTEXT.G4B-volume is read-only)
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

#### First screen if FATTEXT.G4B is used without filename
<img width="1445" height="827" alt="FATTEXT G4B Main screen after opening without file" src="https://github.com/user-attachments/assets/47bd65dc-91d5-4951-ab3b-1216a7bd3e91" />

#### Inline Help of Main menu after F1
<img width="1443" height="805" alt="FATTEXT G4B Inline Help Main screen" src="https://github.com/user-attachments/assets/25a68370-8c2f-4f99-9048-8eb0dfa61858" />

#### Inline Help of Graphics menu after F1
<img width="1444" height="806" alt="FATTEXT G4B Inline Help Graphics menu" src="https://github.com/user-attachments/assets/d3611dc8-59ed-4f50-a852-becf64c242a0" />

#### Good choice in Color menu [BTW on Github screenshots colors are not visible as 'glowing'
<img width="1443" height="814" alt="FATTEXT G4B Choose color in Graphics menu" src="https://github.com/user-attachments/assets/6466e3a7-fb3c-411c-8167-2e7153b9c96d" />

#### Starting writing New file
<img width="1444" height="834" alt="FATTEXT G4B Writing New file" src="https://github.com/user-attachments/assets/848157e3-443f-40e5-b329-1daa0e38a0a5" />

#### Inline Help of Write menu after F1
<img width="1446" height="807" alt="FATTEXT G4B Inline Help for Write menu" src="https://github.com/user-attachments/assets/973944fc-f43c-48b2-9811-f82318bd3feb" />

#### Saving of New file
<img width="1445" height="822" alt="FATTEXT G4B Saving New file" src="https://github.com/user-attachments/assets/5c9321b1-4165-422b-808f-20deeab930bb" />

#### Saving of New file after FILE
<img width="1446" height="811" alt="FATTEXT G4B Saving New file after filename" src="https://github.com/user-attachments/assets/ce0ad186-1e96-47bd-9d88-84c3cf0ad0a0" />

#### Saving of New file after Saving
<img width="1444" height="815" alt="FATTEXT G4B Saving New file after saving" src="https://github.com/user-attachments/assets/b4711f84-d41e-41d2-8405-2b2d3f1d580f" />

#### Inline Help of Edit menu after F1
<img width="1441" height="808" alt="FATTEXT G4B Inline Help Edit menu" src="https://github.com/user-attachments/assets/03ea06c6-99ae-48c6-85ad-92aece42e80d" />

#### Editing of an existing Line
<img width="1437" height="813" alt="FATTEXT G4B Editing a line" src="https://github.com/user-attachments/assets/8b07eef2-f106-425a-b54d-313fe14d896e" />

#### Writing more than one Line from Edit menu and choices to leave writing Lines
<img width="1447" height="815" alt="FATTEXT G4B Choices to leave Writing lines from Edit menu" src="https://github.com/user-attachments/assets/b7e1672a-3062-491a-a74f-420122a9444a" />

#### Saving changes to existing file
<img width="1442" height="822" alt="FATTEXT G4B Saving changes to existing file" src="https://github.com/user-attachments/assets/f05e683a-58cd-4ec2-81dd-fc4b6e7ed46f" />

#### First screen if FATTEXT.G4B is used with filename: always opening in Edit mode
<img width="1442" height="798" alt="FATTEXT G4B Opening existing file in Edit mode" src="https://github.com/user-attachments/assets/2d780e4a-7edb-4390-8c47-edecb35a88f3" />

#### Dialog to Find phrase in text
<img width="1441" height="799" alt="FATTEXT G4B Before Find " src="https://github.com/user-attachments/assets/4951ede1-f8bd-4eb8-a148-072a1db9a188" />

#### Found phrase in text: highlighted
<img width="1441" height="802" alt="FATTEXT G4B After Find " src="https://github.com/user-attachments/assets/24fc29d3-fe11-429b-a182-d852fed95bfe" />

#### Use of Next after finding first phrase
<img width="1440" height="799" alt="FATTEXT G4B After a few Next after first Find " src="https://github.com/user-attachments/assets/ecec4562-66d3-491e-9e2c-be38c6f60e5f" />

#### Dialog to Replace found phrase with new phrase
<img width="1441" height="823" alt="FATTEXT G4B Replacing found 64 MB by 256 MB" src="https://github.com/user-attachments/assets/9c7dceaf-7d65-43bb-b8de-f0d5d715a987" />

#### Result after Replace found phrase with new phrase
<img width="1442" height="819" alt="FATTEXT G4B After replacing found 64 MB with 256 MB" src="https://github.com/user-attachments/assets/efac45ec-f0f0-4670-9c6a-f48c0e828552" />

#### Open dialog with History
<img width="1441" height="799" alt="FATTEXT G4B Open dialog with History" src="https://github.com/user-attachments/assets/b1430bdd-dcb9-4e3a-a499-7967089ea909" />

#### View file after Toggle to Read-only mode and pressing '3' from History above
<img width="1441" height="800" alt="FATTEXT G4B Openend in Read-only mode from History" src="https://github.com/user-attachments/assets/10f0cedc-9a79-4688-b1b9-70006c37f058" />

#### Going to last Line with End after toogle to Edit mode with Ctrl+T: heavy scripting because of maximum of 2048 active lines in Grub4Dos
<img width="1440" height="800" alt="FATTEXT G4B Going to last line with End after CTRL+T to Toggle to Edit mode" src="https://github.com/user-attachments/assets/ec58604b-de00-40ca-9d32-6c190b98a806" />

#### Editing very long lines: split in parts
<img width="1442" height="802" alt="FATTEXT G4B Long lines split in parts if editing" src="https://github.com/user-attachments/assets/c79217c1-251b-4139-aa3c-e8e16d12d648" />

#### Joined Lines backwards
<img width="1443" height="800" alt="FATTEXT G4B Parts of Long lines joint backwards after editing" src="https://github.com/user-attachments/assets/738d5280-256c-4d9b-a7f0-203b3d4a46c0" />

#### Choice for TAB placeholder during Validation
<img width="1919" height="1087" alt="FATTEXT G4B 2 0 Validate TAB and use placeholder" src="https://github.com/user-attachments/assets/f06190d7-0cdc-46bf-9c2f-00552bbf7f4b" />

#### Example: search with re-use existing horizontal TAB placeholder from History [use ArrowUp in set /p command-line]
<img width="1914" height="1088" alt="FATTEXT G4B 2 0 Resuse existing horizontal TAB placeholder from History  ArrowUp in set -p cmd" src="https://github.com/user-attachments/assets/1887a6e0-028d-4717-9c0c-d4ae02333746" />

#### Example: delete or re-use existing horizontal TAB placeholder from History [for re-use ArrowUp in set /p command-line and Join Lines backwards]
<img width="1916" height="1088" alt="FATTEXT G4B 2 0 Delete and Resuse existing horizontal TAB placeholder from History  ArrowUp in set -p cmd and Join lines backwards" src="https://github.com/user-attachments/assets/574a2006-af42-42b4-b21c-69dbb2b2ba54" />

#### Saving horizontal TAB placeholder correctly as 0x09
<img width="1417" height="524" alt="FATTEXT G4B 2 0 saving horizontal TAB placeholder correct as 0x09" src="https://github.com/user-attachments/assets/3e5de877-661c-4a2e-b658-f72328032cb3" />

#### Other color example using png (max)
<img width="1438" height="798" alt="FATTEXT G4B REAL COLOR" src="https://github.com/user-attachments/assets/29d6e18f-bddc-4101-a560-b656337e7cd4" />

#### Other color example with Graphicsmode using png (max)
<img width="1283" height="799" alt="FATTEXT G4B REAL COLOR in Graphicsmode" src="https://github.com/user-attachments/assets/d2c6c190-e7cb-420d-aab4-04e15ce5a280" />

