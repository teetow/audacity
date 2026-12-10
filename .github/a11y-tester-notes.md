This is a test build of Audacity 4 with accessibility fixes that are not in Audacity yet. It is not an official release. Please use it to try the fixes and tell us what your screen reader says.

## Installing

This build is for Windows only, on Intel and AMD processors. It keeps its own settings. It does not change an Audacity you already have installed. Its window is called "Audacity4Development".

Download the file ending in `x86_64.7z`. Extract it; Windows 11 opens 7z files in File Explorer, older Windows needs 7-Zip. Run `bin\Audacity4.exe` from the extracted folder. Windows may say it protected your PC: choose "More info", then "Run anyway".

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
- Pressing and releasing Alt on its own goes to the menu bar.
- Knobs and sliders say their name and value once, not the value twice.
- The plugin dialog on first launch answers the keyboard and reads its buttons.
- The "Getting started" screens: Space on Next turns the page, Up and Down move between the choices, and the last page reads its sections instead of "UpdatesUsage".
- In effect dialogs, Tab to Apply says "Apply, button", not "Audacity4Development, window".
- Keys no longer say their command's name: R, Space and Escape say nothing, where they said "Record", "Stop / Seek" and "Cancel".
- In a time field you are editing, each digit says its value and unit, for example "0, hours", and Home and End go to the first and last digit.
- In the playback position dialog (the [ and ] keys), Enter edits the time digit by digit.
- On a track, Left and Right move the playback cursor, and Shift with Left or Right extends the selection. They say nothing; the selection toolbar shows where the cursor is.

In this build but not yet heard by us, please try:

- With a mouse, menus have one highlight, and moving toward a submenu doesn't close it.
- Error messages (disk full, a failed save to audio.com) answer the keyboard, like the first-launch plugin dialog now does.

## Known problems, not fixed here

- Dialogs are read twice when they open.
- Opening a submenu can read the item you left again.
- Menu items say "checked" or "unchecked" as part of their name, and submenus say "Menu".
- Exploring the window with NVDA object navigation or the JAWS cursor finds only a few controls; most of the window isn't there.
- On a track's header controls, Left and Right move between the controls, not along the track.
- Turning looping, mute or solo on or off by keyboard says nothing yet.

We checked this with NVDA on Windows only. JAWS, Narrator, VoiceOver and Orca haven't been tried; some fixes (the messages) are for Windows only.

## Telling us what you found

Reply where you got this link. Say what you did, what your screen reader said, and which screen reader and version you use.
