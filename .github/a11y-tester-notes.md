This is a test build of Audacity 4 with accessibility fixes that are not in Audacity yet. It is not an official release. Please use it to try the fixes and tell us what your screen reader says.

## Installing

This build keeps its own settings. It does not change an Audacity you already have installed. Its window is called "Audacity4Development".

- **Windows:** download the file ending in `x86_64.7z` (or `arm64.7z` on an ARM computer). Extract it; Windows 11 opens 7z files in File Explorer, older Windows needs 7-Zip. Run `bin\Audacity4.exe` from the extracted folder. Windows may say it protected your PC: choose "More info", then "Run anyway".
- **macOS:** download the file ending in `universal.dmg`. Open it and copy Audacity to a folder other than Applications, for example Downloads, so it doesn't replace an Audacity you have. The first time, macOS refuses to open it: go to System Settings, Privacy & Security, and choose "Open Anyway".
- **Linux:** download the file ending in `x86_64.AppImage` (or `aarch64.AppImage`). Make it executable and run it.

## What's changed

Checked with NVDA on Windows:

- Dialogs with a button on the left side read their buttons.
- Tab moves between the controls in dialogs.
- Left and Right move between menus in the menu bar.
- Alt+F opens the File menu without saying "Home, radio button" first.
- Right in a track's menu no longer moves down to the next item.
- Recent files no longer say "not selected" and "Ctrl+O" on every file.
- Menus and dropdowns no longer start with "Audacity4Development, window".
- Window titles are read once, not three times.
- Messages no longer start with "Home, radio button".
- Arrows on a slider no longer say "Up, slider". Tab in the track area no longer says "Home, radio button".
- Sliders and number fields read their value.
- Knobs and sliders take Page Up, Page Down, Home and End.
- Effect settings say their name, for example "Semitones, spin button, 24".
- The selection toolbar pauses between the label and the time: "Selection start, 00 h 00 m 00.00 s".
- The track name is a button: "Track name: My track, Press Enter to rename".

In this build but not yet heard by us, please try:

- Pressing and releasing Alt on its own goes to the menu bar.
- In a time field you are editing, Home and End go to the first and last digit.
- The plugin dialog on first launch answers the keyboard.
- Knobs and sliders say their name and value once, not the value twice.
- With a mouse, menus have one highlight, and moving toward a submenu doesn't close it.

## Known problems, not fixed here

- Dialogs are read twice when they open.
- In effect dialogs, reaching Apply says "Audacity4Development, window".
- Menu items say "checked" or "unchecked" as part of their name, and submenus say "Menu".
- Left and Right in the track area move between controls, not along the track.
- In time fields, each digit says only "list item".
- The playback position can't be reached with Tab.
- Some keys say their command's name, for example Escape says "Cancel" and Space says "Stop / Seek".
- Other dialogs may still ignore the keyboard while they're open, like the first-launch dialog did.

We checked this with NVDA on Windows only. JAWS, Narrator, VoiceOver and Orca haven't been tried; some fixes (the messages) are for Windows only.

## Telling us what you found

Reply where you got this link. Say what you did, what your screen reader said, and which screen reader and version you use.
