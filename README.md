BULK RENAME v3.0.0
==================

A fast, preview-first bulk file and folder renamer for Windows PowerShell.
Rename with patterns, regex, numbering, dates, folder names, or file content -
review every change before anything is touched, then undo in one click.
Everything runs locally. The scripts need no install to run.


WHAT IS IN THIS FOLDER
----------------------
BulkRename-GUI.ps1          Desktop GUI (Easy and Advanced modes)
BulkRename.ps1              Command-line engine and interactive menu
BulkRename.vbs              Silent launcher for the GUI
BulkRename.ico              App and shortcut icon
BulkRename-Setup-3.0.0.exe  Self-contained installer
BulkRename.gui.json         GUI settings and recent folders (created on first use)
RenameTool-2.1.1.ps1        Older standalone rename tool (kept as-is)


QUICK START
-----------
GUI:     Double-click BulkRename.vbs (or run BulkRename-GUI.ps1).
CLI:     powershell -NoProfile -ExecutionPolicy Bypass -File .\BulkRename.ps1 -Path "C:\Folder" -Preview
INSTALL: Run BulkRename-Setup-3.0.0.exe. It installs per user to
         %LOCALAPPDATA%\BulkRename and adds Desktop and Start Menu shortcuts
         ("Bulk Rename" and "Uninstall Bulk Rename").


GUI - EASY MODE (DEFAULT)
-------------------------
1. Pick a folder (type it, drop it, or click Browse).
2. Choose a preset:
   - Fix names completely
   - Rename by file info / content
   - Rename to folder name (numbered)
   - Remove duplicate " (1)" suffixes
   - Trim & collapse spaces
   - lowercase / UPPERCASE / Title Case names
   - Sequential numbering
   - Add date prefix
   - Clean invalid characters
3. Turn on Subfolders or Hidden files if needed.
4. Review the live preview list, then click Apply Rename.

Choosing "Custom" switches to Advanced mode automatically.


GUI - ADVANCED MODE
-------------------
Switch with the Easy / Advanced buttons. Advanced exposes:
- Rename modes: Replace, Regex, Prefix, Suffix, Number, Format, Case,
  Trim, Insert, Remove, Extension, Clean, Folder, Content.
- Scope: files, folders, or both; depth (-1 = all subfolders); filters
  by wildcard, extension, size, and date; sorting.
- Name format tokens (see below).
- Activity log with an optional run log file.
- Skip confirmations (Advanced only), live preview, save/load settings.


NAME TOKENS
-----------
{name}   original file name       {base}    name without extension
{ext}    extension with dot       {extname} extension without dot
{folder} containing folder        {parent}  folder above that
{n}      sequential number        {content} name from file info or text content
{date}   yyyy-MM-dd               {time}    HH-mm-ss
{yyyy} {MM} {dd} {HH} {min} {sec}


SAFETY AND UNDO
---------------
- Preview first: the GUI shows old -> new names before you apply.
- Stale previews are rejected; changing options asks you to preview again.
- Apply shows a summary prompt unless "Skip confirmations" is enabled.
- Undo Last restores the previous rename using
  %TEMP%\BulkRename\last-undo.json.
- Esc cancels a running preview/apply. The window stays open after Apply.
- Existing names are not silently overwritten; conflicts are skipped and
  reported.


KEYBOARD SHORTCUTS
------------------
Ctrl+P or F5     Preview
Ctrl+Enter       Apply rename
Ctrl+Z           Undo last rename
Ctrl+S           Save current settings
Esc              Cancel the running job


COMMAND LINE
------------
Key parameters:
  -Path <folder>        Folder to process (default: current directory)
  -Mode <name>          Replace, Regex, Prefix, Suffix, Number, Format, Case,
                        Trim, Insert, Remove, Extension, Clean, Folder, Content
  -Find / -Replace      Text replacement (Replace/Regex modes)
  -Prefix / -Suffix     Add text before/after the name
  -NameFormat <text>    Format mode, for example "{date}_{base}_{n}"
  -Target <Both|Files|Directories>
  -Recurse / -Depth <n> Subfolders and depth (-1 = all)
  -Filter / -Exclude / -Extensions
  -MinSizeKB / -MaxSizeKB / -NewerThan / -OlderThan
  -IncludeHidden
  -Preview              Show the plan without renaming
  -Json                 Machine-readable output; -JsonLimit <n> caps rows
  -Force                Skip confirmation
  -LogPath <file>       Write a run log
  -Settings / -SaveSettings <file>
  -Undo                 Undo the last run
  -Version              Print the version

Examples:
  .\BulkRename.ps1 -Path "D:\Photos" -Mode Trim -CollapseSpaces -Preview
  .\BulkRename.ps1 -Path "D:\Music" -Mode Format -NameFormat "{yyyy}_{n}_{base}"
  .\BulkRename.ps1 -Path "D:\Downloads" -Mode Clean -Recurse -Preview -Json
  .\BulkRename.ps1 -Undo
  .\BulkRename.ps1 -Path "." -Mode Regex -Find "^IMG_(\d+)" -Replace 'Photo_$1'


RENAME MODES
------------
Clean      Strip invalid characters and fix " (1)"/"- Copy" duplicate suffixes.
Folder     Name files after their containing folder (numbered when used with {n}).
Content    Use file version info (programs) or the first text line (text files).
Case       Lower, Upper, Title, or Sentence case.
Number     Sequential numbering with padding.
Format     Build names from tokens.
Extension  Change or normalize the extension.
Plus Replace, Regex, Prefix, Suffix, Trim, Insert, and Remove.


SETTINGS AND FILES
------------------
GUI settings:     BulkRename.gui.json (next to the GUI script)
CLI settings:     BulkRename.settings.json (via -Settings / -SaveSettings)
Undo data:        %TEMP%\BulkRename\last-undo.json
Installed files:  %LOCALAPPDATA%\BulkRename
Uninstall key:    HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\BulkRename


NOTES
-----
- Requires PowerShell 5.1 or newer. The GUI uses Windows Forms (built in).
- The installer accepts /silent, /quiet, or /s for unattended setup.
- Uninstall from Apps & features, the Start Menu "Uninstall Bulk Rename"
  shortcut, or by running Uninstall.ps1 in the install folder.
- RenameTool-2.1.1.ps1 is an earlier experiment and is independent of v3.0.0.


VERSION
-------
Bulk Rename 3.0.0
