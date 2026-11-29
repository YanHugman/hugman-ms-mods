# Elektron Model:Samples mods

Unofficial mods for Elektron Model:Samples OS 1.13.

These started as small fixes for my own unit. Sharing them in case they're useful to anyone else.

<img src="media/cover.png" alt="Elektron Model:Samples mods by Yan Hugman" width="50%">

## Warning

These mods are unofficial and not affiliated with or endorsed by Elektron. Installing modified firmware is at your own risk. Using modified firmware may void your warranty. The author takes no responsibility for any damage, data loss or other problems. Back up your projects and samples before flashing, and keep the stock OS file at hand.

## Requirements

- Elektron Model:Samples
- The stock Model:Samples OS 1.13 file from [Elektron's website](https://www.elektron.se/)
- A web browser for [Elekloader](https://elekloader.github.io/shop/)
- Elektron Transfer, or any other tool that can send a SysEx OS update

## Installation

1. Download the `.elemod` files you want from the [elemod](elemod) folder.
2. Open [Elekloader](https://elekloader.github.io/shop/) and pick **Model:Samples** as your device.
3. Add your stock OS 1.13 file.
4. Press **+ Add your own .elemod** and add the downloaded files. The required `core` mod is added automatically.
5. Press **Build** and download the custom `.syx` file.
6. Send it to your Model:Samples like any OS update.

All mods were tested on my own Model:Samples running OS 1.13.

## Mods

### Project name 2.2

The name of the current project is shown at the top left of the main screen as a number and a name (for example, 01:STOCK).

<img src="media/project-name-01.png" alt="Project name" width="265">

For a new, unsaved project only the name is shown, without a number.

<img src="media/project-name-02.png" alt="Project name" width="265">

OS 1.13 only.

Download: [project-name-2.2.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/project-name-2.2.elemod)

---

### +Drive FSI (free space indicator) 1.0

Shows the free space of the +Drive (for example +D:957MB) in a strip under the header in view of the sample browser.

<img src="media/%2Bdrive_fsc-01.png" alt="+Drive FSI (free space indicator)" width="265">

<img src="media/%2Bdrive_fsc-02.png" alt="+Drive FSI (free space indicator)" width="265">

The value is in binary megabytes. For OS 1.13 only.

Download: [drive-fsi-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/drive-fsi-1.0.elemod)

---

### Track name overlay 2.1

When switching a track silently, [TRACK] + [T1-T6], an overlay with the name of the sample loaded on the track appears on the main screen. The stock firmware has this too, but the sample name is shown for 1 second and shows the first 12 characters of the name in 2 lines. This mod shows 15 characters in one line.

<img src="media/track-name-overlay-01.png" alt="Track name overlay" width="265">

More than 15 characters the mod splits into 2 lines with a hyphen at the break, up to 29 characters.

<img src="media/track-name-overlay-02.png" alt="Track name overlay" width="265">

More than 29 characters, the mod shows the first 28 with an ellipsis at the end.

<img src="media/track-name-overlay-03.png" alt="Track name overlay" width="265">

The name is also shown when pressing the active track again, which does not happen in the stock firmware. It stays visible while the [TRACK] button is held and disappears soon after [TRACK] is released. Compatible with the 'LOCKS counter' mod. For OS 1.13 only.

Download: [track-name-overlay-2.1.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/track-name-overlay-2.1.elemod)

---

### LOCKS counter 1.0

Changes the position of the elements of the right part of the main screen (pan at the top, track number in the middle, volume under it) and displays the number of occupied slots in LOCKS of the current pattern (for example SLK:12/20).

<img src="media/locks-counter-01.png" alt="LOCKS counter" width="265">

Pad samples are not counted. When used with 'Track name overlay' and when it is activated, the right part of the screen keeps the standard layout. It already contains its own layout of the right part, so this mod should not be combined with other mods that change the right part of the main screen. OS 1.13 only.

Download: [locks-counter-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/locks-counter-1.0.elemod)

---

### LOCKS cleaner 1.0

When the LOCKS folder is full, a prompt appears to delete the samples that are not used by any trig of the current pattern (Yes / Cancel), after confirmation the message 'Unused samples unloaded from LOCKS' is shown.

<img src="media/locks-cleaner-01.png" alt="LOCKS cleaner" width="265">

<img src="media/locks-cleaner-02.png" alt="LOCKS cleaner" width="265">

When trying to add a new lock trig, and if all samples are used, the message 'Can't add sample: LOCKS folder full, all samples in use' is shown.

<img src="media/locks-cleaner-03.png" alt="LOCKS cleaner" width="265">

Pad samples are never affected. For OS 1.13 only.

Download: [locks-cleaner-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/locks-cleaner-1.0.elemod)

---

### LOCKS duplicate fix 1.0

If for some reason you need to assign a sample from a pad to a sample lock (for example, to create two-voice polyphony), note that the stock firmware has a small bug: when assigned from the +Drive, the sample is loaded a second time into the LOCKS folder, using up one of the 20 slots. (If you assign it from the LOCKS folder, it is not duplicated, but not everyone pays attention to that.) Now, even when you assign from the +Drive a sample that is already on a pad, it is not duplicated and does not use up an extra slot.

Download: [locks-duplicate-fix-1.0.elemod](https://github.com/YanHugman/hugman-ms-mods/releases/latest/download/locks-duplicate-fix-1.0.elemod)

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

Elektron and Model:Samples are trademarks of Elektron Music Machines MAV AB.
