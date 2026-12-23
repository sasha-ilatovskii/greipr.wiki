# Greipr on norns

Use monome norns as the USB MIDI host between your controllers and an Elektron Digitakt II or Digitakt I (OS 1.52A+). For the browser edition, see the [Web guide](Web).

## Install and connect

1. Open [maiden](https://monome.org/docs/norns/maiden/) and run this command in the REPL:

   ```text
   ;install https://github.com/sasha-ilatovskii/greipr
   ```

2. Load Greipr from the norns **SELECT** menu. Connect your Digitakt I or II and your controllers to norns over USB.
3. In **SYSTEM → DEVICES → MIDI**, assign your Digitakt to **P01** and your controllers to **P02–P16**. Keep the same slot assignments when moving between profiles because mappings refer to port numbers.
4. If you are using **Digitakt I**, switch **DEVICE** from **DT2** to **DT1** in Greipr settings first.
5. Apply the Digitakt settings below. In Greipr, hold **K1 + K2 + K3**, then press **K3 (GET)** to read the MIDI configuration and run the initial sync.

## Set up Digitakt

Open **SETTINGS → MIDI CONFIG → PORT CONFIG** on your Digitakt (I or II).

| Setting | Recommended value | What it enables |
| --- | --- | --- |
| INPUT FROM | USB or MIDI+USB | Receiving routed MIDI from Greipr |
| RECEIVE CC/NRPN | On | Applying routed parameter changes |
| OUTPUT TO | USB or MIDI+USB | Sending parameter changes to Greipr |
| PARAM OUTPUT | CC or NRPN | Destination Learn and live pickup anchors |
| ENCODER DEST | INT + EXT | Sending encoder moves over MIDI |
| TRIG KEY DEST / MUTE DEST | INT + EXT | Trig and mute state tracking |
| OUTPUT CH | TRK CH | Tracking by track channel |

Enable **PROG CH SEND** under **MIDI CONFIG → SYNC** if you use Greipr's **PC** setting to sync on pattern changes. For **AUTO CH**, use **POLL** in Greipr settings if you need active-track updates for **Current** targets. Keep the track MIDI channels on both devices aligned.

For the device-side options, see the MIDI Config section of the [Elektron Digitakt II manual](https://www.elektron.se/support-downloads/digitakt-ii) or [Elektron Digitakt manual](https://www.elektron.se/support-downloads/digitakt).

### Digitakt I vs II

- **Digitakt II (`DT2`):** 16 audio/MIDI tracks (`T1–T16`), guided machine editor for Source/Filter Data parameters, Chorus and Master Overdrive in Global FX.
- **Digitakt I (`DT1`, OS 1.52A+):** 8 audio tracks (`T1–T8`) plus 8 MIDI tracks (`M1–M8`: MIDI CC VAL 1–8 on CC 70–77, LFO 1–2, Track Mute, and Pattern Mute), dedicated named parameters (`Tune`, `Play Mode`, `Loop`, `Filter Type`, `Base`/`Width` filter, `SRR`).
- **Mismatch protection:** When connected over USB MIDI, Greipr verifies the unit hardware ID via `0x54`. If it does not match the selected **DEVICE**, Greipr flags **WRONG DEVICE**, stays in **SAFE**, and blocks **ARM** until you switch **DEVICE** to match. (Over DIN MIDI or emulators without a USB hardware ID, **ARM** is not blocked.)

SysEx sync reads the device state. Routing, snapshot recall, and morphing send parameter changes over MIDI when armed.

## Learn a mapping

1. Hold **K1** and turn **E1** to reach **CTRL**. Select **+CREATE&EDIT** with **E1** and hold **K3** to open a draft.
2. In **SRC**, use **E2** to select **LRN** and press **K3**. Move a controller knob or fader.
3. Turn **E1** to **TGT 1**, select **LRN** with **E2**, press **K3**, and turn the target encoder on Digitakt. For a first mapping, try track 1 filter frequency.
4. Press **K1 + K3** to save the draft. **K1 + K2** cancels draft changes. In **LIVE**, use **K1 + K2** to arm if needed. In pickup mode, sweep the controller through the current Digitakt value to take over.

In the editor, **E1** switches between **SRC** and targets, **E2** selects a field, and **E3** edits it. To make a macro, go to **TGT +NEW** and press **K3**. In **FDBK**, create a separate rule to send a Digitakt value or state to a controller LED or ring.

## Perform with snapshots

**LIVE** shows four recent mapping cards at rest. A visible mapping updates in place when it fires again.

| Control on LIVE | Action |
| --- | --- |
| K1 + K3 | Read Digitakt state and refresh **LS** (Last Sync) |
| K1 + K2 | Toggle ARM / SAFE |
| E1 | Select a user slot **S1–S4** |
| Hold K3 / tap K3 | Capture or manage the selected slot / recall it |
| Hold K2 | Inspect which parameters are included in the selected slot |
| Tap K2 | Recall **LS** |
| E2 / E3 | Morph toward **LS** / the selected user slot |

To try a morph, sync first, capture **S1**, adjust the mapped filter, then turn **E3** toward the saved state. Return to **SAFE** when you need to move the hardware controls without routing their changes.

## Save or move profiles

- In **PRFL**, turn **E1** to a saved profile and hold **K3** to load it. Hold **K1 + K3** in **PRFL** to save the active profile.
- Profiles are device-scoped via the optional root YAML key `device: dt1 | dt2` (omitted defaults to `dt2`). **PRFL** lists only profiles matching the currently selected **DEVICE**.
- Back up named profiles from `~/dust/data/greipr/profiles/`. To import a YAML profile, drop it in `~/dust/data/greipr/import/` and reload Greipr. Check the MIDI port slots on the destination setup.

## Troubleshoot

- **`WRONG DEVICE` warning / cannot arm.** The connected USB hardware does not match the selected **DEVICE** (`DT2` / `DT1`). Switch **DEVICE** in Greipr settings to match your unit, then re-run **GET** in diagnostics.
- **No sound change from the controller.** Check the controller slot, mapping enable state, **ARM**, and Digitakt **INPUT FROM**. In pickup mode, cross the synced parameter value.
- **Destination Learn hears nothing.** Check **OUTPUT TO**, **PARAM OUTPUT**, and **ENCODER DEST**. Re-run **GET** in Greipr diagnostics.
- **Track changes refresh the wrong targets.** Verify track channels and **OUTPUT CH**. If using **AUTO CH**, check **POLL**. For pattern changes, check both Digitakt **PROG CH SEND** and Greipr **PC** sync.
