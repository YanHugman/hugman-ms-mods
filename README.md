# Elektron Model:Samples mods

Unofficial mods for Elektron Model:Samples. For OS 1.13 only.

These started as small fixes for my own unit. Sharing them in case they're useful to anyone else.

Including **Song Chain**: a pattern chain you can finally edit and keep!

<img src="media/cover.png" alt="Elektron Model:Samples mods by Yan Hugman" width="450">

## Warning

These mods are unofficial and not affiliated with or endorsed by Elektron. Installing modified firmware is at your own risk. Using modified firmware may void your warranty. The author takes no responsibility for any damage, data loss or other problems. Back up your projects and samples before flashing, and keep the stock OS file at hand.

## Requirements

- Elektron Model:Samples
- The stock Model:Samples OS 1.13 file from [Elektron's website](https://www.elektron.se/)
- A web browser for [Elekloader](https://elekloader.github.io/shop/)
- Elektron Transfer, or any other tool that can send a SysEx OS update

## Installation

1. Download the `.elemod` files you want using the Download link under each mod, or all at once from the [Releases](https://github.com/YanHugman/hugman-ms-mods/releases/latest) page
2. Open [Elekloader](https://elekloader.github.io/shop/) and pick **Model:Samples** as your device.
3. Add your stock OS 1.13 file.
4. Press **+ Add your own .elemod** and add the downloaded files. The required `core` mod is added automatically.
5. Press **Build** and download the custom `.syx` file.
6. Send it to your Model:Samples like any OS update.

All mods were tested on my own Model:Samples running OS 1.13.

## Mods

### Project name 2.3

The name of the current project is shown at the top left of the main screen as a number and a name (for example, 01:STOCK).

<img src="media/project-name-01.png" alt="Project name" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="media/project-name-02.png" alt="Project name" width="200">

For a new, unsaved project only the name is shown, without a number.

Download: [hugman-project-name-2.3.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/hugman-project-name-2.3.elemod)

---

### Track name overlay 2.1

When switching a track silently, [TRACK] + [T1-T6], an overlay with the name of the sample loaded on the track appears on the main screen. The stock firmware has this too, but the sample name is shown for 1 second and shows the first 12 characters of the name in 2 lines. This mod shows 15 characters in one line.

<img src="media/track-name-overlay-01.png" alt="Track name overlay" width="200">

More than 15 characters the mod splits into 2 lines with a hyphen at the break, up to 29 characters.

<img src="media/track-name-overlay-02.png" alt="Track name overlay" width="200">

More than 29 characters, the mod shows the first 28 with an ellipsis at the end.

<img src="media/track-name-overlay-03.png" alt="Track name overlay" width="200">

The name is also shown when pressing the active track again, which does not happen in the stock firmware. It stays visible while the [TRACK] button is held and disappears soon after [TRACK] is released. Compatible with the 'LOCKS counter' mod.

Download: [hugman-track-name-overlay-2.1.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/hugman-track-name-overlay-2.1.elemod)

---

### +Drive FSI (free space indicator) 1.0

Shows the free space of the +Drive (for example +D:957MB) in a strip under the header in view of the sample browser.

<img src="media/%2Bdrive_fsc-01.png" alt="+Drive FSI (free space indicator)" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="media/%2Bdrive_fsc-02.png" alt="+Drive FSI (free space indicator)" width="200">

The value is in binary megabytes.

Download: [hugman-drive-fsi-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/hugman-drive-fsi-1.0.elemod)

---

### LOCKS duplicate fix 1.0

If for some reason you need to assign a sample from a pad to a sample lock (for example, to create two-voice polyphony), note that the stock firmware has a small bug: when assigned from the +Drive, the sample is loaded a second time into the LOCKS folder, using up one of the 20 slots. (If you assign it from the LOCKS folder, it is not duplicated, but not everyone pays attention to that.) Now, even when you assign from the +Drive a sample that is already on a pad, it is not duplicated and does not use up an extra slot.

<img src="media/locks-duplicate-fix-01.png" alt="LOCKS duplicate fix" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="media/locks-duplicate-fix-02.png" alt="LOCKS duplicate fix" width="200">

Download: [hugman-locks-duplicate-fix-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/hugman-locks-duplicate-fix-1.0.elemod)

---

### LOCKS counter 1.0

Changes the position of the elements of the right part of the main screen (pan at the top, track number in the middle, volume under it) and displays the number of occupied slots in LOCKS of the current pattern (for example SLK:12/20).

<img src="media/locks-counter-01.png" alt="LOCKS counter" width="200">

Pad samples are not counted. When used with 'Track name overlay' and when it is activated, the right part of the screen keeps the standard layout. It already contains its own layout of the right part, so this mod should not be combined with other mods that change the right part of the main screen.

Download: [hugman-locks-counter-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/hugman-locks-counter-1.0.elemod)

---

## LOCKS cleaner 1.0

When the LOCKS folder is full, a prompt appears to delete the samples that are not used by any trig of the current pattern (Yes / Cancel), after confirmation the message 'Unused samples unloaded from LOCKS' is shown.

<img src="media/locks-cleaner-01.png" alt="LOCKS cleaner" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="media/locks-cleaner-02.png" alt="LOCKS cleaner" width="200">

When trying to add a new lock trig, and if all samples are used, the message 'Can't add sample: LOCKS folder full, all samples in use' is shown.

<img src="media/locks-cleaner-03.png" alt="LOCKS cleaner" width="200">

Pad samples are never affected.

Download: [hugman-locks-cleaner-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/hugman-locks-cleaner-1.0.elemod)

---

## Song Chain 1.2

### **A pattern chain you can finally edit and keep!** (only one for now)

Song Chain lets you save and edit both chains made the stock way and chains you build row by row in CONFIG > Song. A chain holds up to 64 patterns and is saved with the project.

#### Install

In elekloader, click "+ Add your own .elemod" and add both files:
`hugman-song-chain-1.2.elemod` and `modkit-0.5.elemod` (modkit by drumkilla, needed for
saving). Tick the mod and build the firmware.

#### How to use

Make a chain the usual way. To save it, hold LEVEL/DATA on the main screen: "Chain saved to song" appears. You can also save it while the chain is playing. A new save replaces the chain saved before. To save, the chain must have at least two patterns.

<img src="media/song-chain-08.png" alt="Song Chain" width="200">

As usual, when you select any pattern, the sequencer switches to playing the selected pattern. To start playing the saved chain again, hold [TRACK] on the main screen and push LEVEL/DATA. It starts from the first row after the current pattern ends.

You can also edit the saved chain or build one from scratch: go to CONFIG > Song.

<img src="media/song-chain-01.png" alt="Song Chain" width="200">

There are 64 rows, one pattern per row.

<img src="media/song-chain-02.png" alt="Song Chain" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="media/song-chain-06.png" alt="Song Chain" width="200">

- Turn LEVEL/DATA to move between rows.
- Push LEVEL/DATA to edit the bank, turn to change it.
- Push again to edit the pattern number, turn to change it.

<img src="media/song-chain-03.png" alt="Song Chain" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="media/song-chain-04.png" alt="Song Chain" width="200">

- Push again to finish the row.

<img src="media/song-chain-05.png" alt="Song Chain" width="200">

- [FUNC] + [BACK] deletes the row where the cursor is.
- [FUNC] + [REC] inserts an empty row where the cursor is. It does nothing when the last row is in use.

<img src="media/song-chain-07.png" alt="Song Chain" width="200">

- Empty rows are skipped when the chain plays.

If you change the chain while it plays, start it again to hear the changes.

The saved chain is stored with the project, so save the project to keep it. It also stays with the project when you back it up to your computer and load it back with Transfer. A new project starts with an empty chain.

#### Works with

Works with all other mods in this repository.

#### License

modkit-0.5.elemod is by drumkilla, included unchanged under the MIT license (see [LICENSE-modkit.txt](LICENSE-modkit.txt)).

Download: [hugman-song-chain-1.2.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/hugman-song-chain-1.2.elemod), [modkit-0.5.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/modkit-0.5.elemod)

## Recovery

The mods change only the main OS. The bootloader is never touched, so the stock OS file always brings the unit back.

If the custom OS does not start:

1. Hold **FUNC** while powering on to open the STARTUP MENU.
2. Press **TRIG 4** (OS UPGRADE).
3. Send the stock OS 1.13 `.syx` file over 5-pin MIDI (not USB).

## Feedback

Found a bug or have an idea? Open an issue in the [Issues](../../issues) tab.

## Support

If you find these mods useful, you can support me via [PayPal](https://paypal.me/jansbak).

## Credits

- [drumkilla](https://github.com/drumkilla) and his [elektron-model-tweaks](https://github.com/drumkilla/elektron-model-tweaks) project, which these mods build on
- [Elekloader](https://elekloader.github.io/shop/), used to build the custom OS
- The digiemu emulator, used for testing

## License

MIT, see [LICENSE](LICENSE).

modkit-0.5.elemod is by drumkilla, included unchanged under the MIT license (see [LICENSE-modkit.txt](LICENSE-modkit.txt)).

Elektron and Model:Samples are trademarks of Elektron Music Machines MAV AB.
