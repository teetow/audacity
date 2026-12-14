# Audacity 4 with a screen reader

**Can you get past startup, set Pan by ear and close a project without risking your edits?** These three tasks expose five bugs on Windows. The first three fixes let users answer dialogs independently. The last two let them hear a control’s value as they change it.

[Windows build progress](https://github.com/teetow/audacity/actions/runs/49270092073) · [Baseline build](https://github.com/teetow/audacity/actions/runs/49270310750) · [All accessibility reports](https://github.com/teetow/audacity/issues/44)

## Freeze decision

**Take responsibility for all three tasks in one Audacity release change.** Ask the team to accept a short-lived patch against the pinned framework so the fixes can ship on Audacity’s schedule.

1. **Protect entry and exit together.** Take A1, M1 and M2. A user must be able to answer the plugin prompt and identify every choice before activating it in the save prompt.
2. **Take the two Pan fixes together.** M9 removes the competing command title. Muse 269 provides the missing number. If either fails verification, defer the pair and retest the dialogs on the smaller build.
3. **Own the maintenance.** Keep the official submodule URL and revision. Apply the framework patch to a copy in the build directory, fail the build if it no longer applies, and run the keyboard checks on a clean build. Recheck at every dependency update and remove the patch once the pinned framework supplies the fixes.

**Evidence and limits.** This fork tests the five changes by pinning a Muse fork. Audacity’s [submodule check](../../.github/workflows/au4_check_submodules.yml) requires the official URL and an upstream commit. A local staging check reproduced all five modified framework files byte for byte from the official pin plus one patch. The proposed release packaging still needs a clean build and tests of its own.

## A one-minute demo

Open **NVDA → Tools → Speech viewer** so everyone can follow the words. Import a disposable WAV file. With the track focused, press Tab to the track name, then Right twice to Pan. Press Up twice. Ask the room where Pan landed.

| Action | Before | With the fixes |
| --- | --- | --- |
| Focus Pan | “Pan, slider” | “Pan, slider, 0” |
| Press Up twice | “Up, slider” each time | “1”, then “2” |
| Close with unsaved edits and press Tab | “Next panel, button” | “Don’t save, button” |
| Press Shift+Tab | Same panel again | “Save, button” |

Press Escape to cancel. **Use a test file.** Activating Don’t save discards unsaved edits.

These are short excerpts from the 9 December reports and the 10 December integration test, with screenshots from that broader test build. The five-fix build is being checked separately. Speech can include a window or panel name.

## 1. Get past startup

![Audio plugin validation asks whether to validate new plugins. Skip this time has keyboard focus beside Validate.](validate.png)

### A1 · The plugin prompt ignores the keyboard

**Problem.** When Audacity finds an unfamiliar plugin, a keyboard user can get stuck before reaching the editor. A mouse click can release queued keystrokes into whatever has focus next.

**Cause.** The callback that opens the startup page continues into plugin validation. The blocking prompt waits for an answer while holding the same queue that processes keyboard commands.

**Solution.** Schedule the rest of startup with `Unblock::call`. The callback returns before validation opens its prompt, leaving the queue free to process input.

**Check.** Start with a newly detected plugin. From Validate, press Right to reach Skip this time, then Enter. The dialog should close immediately. Tab and speech also exercise the two dialog fixes below.

[Report 24](https://github.com/teetow/audacity/issues/24) · [Audacity change](https://github.com/teetow/audacity/commit/f27b7ba81984c87dbba289a6f85f3c41daf6ccd2)

## 2. Know what Enter will do

![Unsaved changes shows Save, Don’t save and Cancel. A white outline marks Don’t save after one Tab from Save.](save.png)

### M1 · The buttons are visible but their names go unheard

**Problem.** Close a modified project. Even when an arrow moves the visible outline, the screen reader can stay on the warning or announce “Right, button”. The listener cannot tell which choice Enter will activate.

**Cause.** A separator spaces the left button away from the others. Casting that separator to a `FlatButton` returns null. Reading its navigation property stops the routine that makes the buttons accessible.

**Solution.** Skip the separator in all three loops that inspect buttons, including the one that restores accessibility.

**Check.** From Save, press Right three times. Listen for Don’t save, Cancel, then Save. Using Right here isolates the button names from Tab behavior.

[Report 25](https://github.com/teetow/audacity/issues/25) · [Muse change](https://github.com/teetow/muse_framework/commit/19322788c9b2a5c53895eea8ae0b7640502b00a2)

### M2 · Tab keeps returning to the same button

**Problem.** Pressing Tab fails to reach the next choice. A user has to discover the arrow keys to leave Save.

**Cause.** Tab normally switches panels. In a dialog with one enabled panel, that takes focus straight back to the same panel.

**Solution.** In an exclusive section with one enabled panel, move through its controls. Let the panel handle the direction first so it can transfer screen reader focus from the message to the buttons.

**Check.** Starting on Save, press Tab three times. Expect Don’t save, Cancel, Save. Shift+Tab should move in reverse and wrap. Escape cancels the close.

[Report 26](https://github.com/teetow/audacity/issues/26) · [Muse change](https://github.com/teetow/muse_framework/commit/7c8c8391dd29bc3861ff5f7d5cb05863938ba9c9)

## 3. Hear the result of an adjustment

![The white square on the left of the track surrounds the Pan knob. The small change in angle is hard to see even with sight.](pan.png)

### M9 · The command name masks the result

**Problem.** Up on Pan can say “Up, slider” on every press. Tabbing to a track can announce an unrelated Home radio button first.

**Cause.** Navigation commands have titles for shortcut settings. When focus and the control name stay the same, Muse automatically speaks the command title. The old announcement mechanism can briefly move focus elsewhere.

**Solution.** Skip automatic title announcements for Muse navigation and application command scopes ending in `-navigation`. Keep the titles in shortcut settings. Other commands still use the existing announcement mechanism.

**Check.** Press Up on Pan. Listen for any stray “Up” or “Track menu” before the number. This fix removes competing speech. The next one supplies the number.

[Report 34](https://github.com/teetow/audacity/issues/34) · [Muse change](https://github.com/teetow/muse_framework/commit/39588f8bd9d14a93c86fe5b1438198482b924b80)

### Muse 269 · The current number is missing

**Problem.** “Pan, slider” identifies the control but leaves the listener guessing its position. Silencing navigation titles alone can leave a blank announcement.

**Cause.** Qt asks the accessibility interface for the control’s value as text. Muse leaves that field empty and advertises a text interface even for controls that cannot edit text.

**Solution.** Omar Ibrahim’s patch returns the accessible value to Qt, limits the text interface to editable text and exposes groups as groups on Windows.

**Check.** On a fresh track, focus Pan and listen for zero. Up, Up, Down should give 1, 2, 1. Compare those numbers with the values exposed through Windows UI Automation.

[Report 35](https://github.com/teetow/audacity/issues/35) · [Muse change in this build](https://github.com/teetow/muse_framework/commit/563cea01ff3eb07ef5833260bb07e4bab89942b1)

## Scope and remaining risk

The test branch starts at Audacity `3dd9995206` and Muse `469f44a5b`. [Audacity 04383e4ada](https://github.com/teetow/audacity/commit/04383e4ada75351c3a7b364f1f405465c240a616) pins [the four Muse fixes](https://github.com/teetow/muse_framework/compare/469f44a5b...563cea01f). Both branches live on the forks. The normal accessibility backend stays in place.

- **JAWS recording is unverified.** Check R, Space and playback separately with a JAWS user. A spoken command title alone cannot confirm recording started.
- **Exploring the editor by object navigation remains limited.** These fixes address keyboard paths. [Report 43](https://github.com/teetow/audacity/issues/43) covers the accessibility tree.
- **Shared framework risk.** The Muse changes have not been tested in MuseScore. Check a multi-panel dialog and a slider there before considering broader adoption.
