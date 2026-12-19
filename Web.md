# Greipr on the web

[Open Greipr](https://sasha-ilatovskii.github.io/greipr/) in desktop Chrome or Edge for Web MIDI with SysEx. The browser runs the same Lua routing engine as the [norns edition](Home) in WebAssembly.

## Connect and sync

1. Connect Digitakt II and your MIDI controllers to the computer over USB. Open Greipr and allow MIDI access, including SysEx, when prompted.
2. Open **STNG → MIDI PORTS**. Assign Digitakt II to **P01** and your controllers to **P02–P16**. Use **RESCAN** if a device is missing. Mappings use these slot numbers, so keep them consistent when moving a profile between setups.
3. Configure Digitakt II using the [port settings table](Home#set-up-digitakt-ii). Check **INPUT FROM** and **OUTPUT TO** for USB, **RECEIVE CC/NRPN** for routing, and **PARAM OUTPUT** plus **ENCODER DEST** for Learn.
4. Open **STNG → DT2 CONFIG** and tap **GET 0x54 + SYNC**. The resulting diagnostics show which settings need attention. Use **SYNC** in the top bar to refresh the current Digitakt II state.

You can open the [in-app manual](https://sasha-ilatovskii.github.io/greipr/?manual) and explore the demo profile without hardware.

## Map a controller

1. In **CNTR**, tap **+ NEW**. Use **LEARN VAL** and move a control on your controller.
2. Tap **LEARN DST** and turn an encoder on Digitakt II. For example, try track 1 filter frequency. Tap **SAVE** to commit the mapping draft.
3. Hold the top-bar **SAFE / ARMD** badge for one second if needed to enter **ARMD**. With **PCK** (pickup), sweep the controller through the current device value before it takes over.

Add a destination in the inspector to turn one source into a macro. Choose **+ WATCH** to track a Digitakt II parameter for snapshot capture without assigning a source. Use **FDBK** for separate rules that drive controller LEDs or rings.

## Use LIVE and snapshots

The four-row LIVE readout updates visible mappings in place. A mapping that fires while off-screen enters at the top. **LS** contains values from the last sync and **S1–S4** are your saved scenes.

| Where | Gesture | Result |
| --- | --- | --- |
| Top of S1–S4 | Hold | Capture an empty slot or manage a filled slot |
| Top of S1–S4 | Double-tap | Open the snapshot scope editor |
| Bottom of LS or S1–S4 | Double-tap | Recall the snapshot |
| Bottom of LS or S1–S4 | Drag down | Morph toward the snapshot and leave the morph where released |

For a quick test, hold the top of **S1**, change the mapped filter, then drag down on the bottom of **S1**. **SAFE** mutes controller routing and snapshot output to Digitakt II.

## Save and back up your setup

The active session and named profiles are stored in the browser's IndexedDB. A star beside the profile name indicates changes to the active session. Use **SAVE** in **PROFILES**, or **Cmd/Ctrl + S**, to update the named profile.

- Use **.YAML** in a profile's action strip to export it for another browser or norns. Import a YAML file from **PROFILES** or drop it on the profile screen.
- Use **BACKUP** in **PROFILES** to download a JSON archive of saved profiles and engine configuration. Export before moving to another browser or deleting site data.

## Install offline and get updates

Open the app online first. Use the browser's install option if you want a standalone window. After the first successful load and cache setup, Greipr can reopen offline on that browser.

Starting with **v0.7.1**, Greipr reloads an open tab when the updated service worker activates. GitHub Pages serves the HTML and service worker with a 10-minute cache lifetime, so a fresh deployment may take a few minutes to reach you. When upgrading from **v0.7.0**, a normal reload after the new worker is available may be needed. Check the installed version in **STNG**.

## Troubleshoot

- **MIDI devices are missing.** Use a browser with Web MIDI support, allow the site's MIDI and SysEx permission, then go to **STNG → RESCAN**.
- **The control moves but the sound does not change.** Check **ARMD**, source slot and channel, pickup state, and Digitakt II **RECEIVE CC/NRPN**.
- **LEARN DST does not see an encoder.** Check Digitakt II MIDI output settings and re-run **GET 0x54 + SYNC**.
- **Current track does not follow Digitakt II.** Verify track and auto-channel settings. With **AUTO CH**, use **STNG → ENGINE → TRK POLL** if you need active-track updates.

For a full reference to gestures, mapping modes, feedback, and snapshots, open the [in-app manual](https://sasha-ilatovskii.github.io/greipr/?manual).
