# ProTracker for the original Polyend Tracker

A ProTracker (Amiga) mode for the **original Polyend Tracker** (MK66), built from the open-source Polyend Tracker CE firmware. It boots straight into a four-channel, 64-row, 31-sample ProTracker 2.3D style editor and player, and loads and saves genuine Amiga `.mod` files. The replayer is ported from [pt2-clone](https://github.com/8bitbubsy/pt2-clone) by Olav Sorensen (BSD 3-Clause, see [`NOTICE.md`](NOTICE.md)).

> **Status: beta, not yet tested on an original Tracker.** This is the Tracker+ firmware 0.9.30 ([hannibalpeck/PolyTracker](https://github.com/hannibalpeck/PolyTracker), tested on a real Tracker+) carried over to the original Tracker, plus the pattern pad lights (0.9.31). It compiles and links for the MK66, and the ProTracker core has host-side unit tests (`tests/protracker`), but nothing has been confirmed on the unit yet. Keep the recovery steps below in mind when flashing.

This firmware is for the original Tracker only (build target `make original`). The stock Tracker+ and Mini targets are not built from this repository. The stock pattern, song, sample editing, instrument, performance and project screens were removed. What is kept: the ProTracker screen, Config, Master, the sample recorder and the sample loader.

## What it does (version 0.9.31 beta)

* Boots directly into the ProTracker screen. Songs live in `/Mod` on the SD card; saving never overwrites an existing file (`name-N.mod`). The last song is loaded again after a restart, unsaved changes included when the unit was shut down with the power button.
* Plays with ProTracker 2.3D semantics: period tables and finetune, vibrato/tremolo tables, funk repeat, CIA tempo quirk, the E0x LED filter, and 20% default stereo separation. Known original quirks are kept on purpose.
* Reads `M.K.`, `M!K!`, `FLT4`, `4CHN` and `N.T.` modules (6 and 8 channel modules are refused). Writes `M.K.` (or `M!K!` above 64 patterns).
* Limits follow the .mod format: 4 tracks, 64 rows, 31 samples (8 bit, at most 65534 bytes), patterns 0-99, 128 order slots, the 29 ProTracker effects.
* Module memory (2.125 MB) is taken from the stock sample memory, which is 11.25 MB on the original Tracker. The music of SD card extras borrows the end of the sample memory only while an extra runs (see Extras).

### Screens

| Button | Screen |
|---|---|
| **Pattern** | The ProTracker pattern editor in the stock Polyend look: four tracks, live recording (Play + Rec), 48-pad note map (pad 13 = C-3), Note/Instr/Fx popups with the 29 effects, effect values on the jogwheel with ProTracker ranges, track/pattern copy and paste, selection, mute, Undo/Redo, VU meters. While Pattern is held the pads light up for every pattern with data (top left = pattern 00), the current one brightest, and a pad picks that pattern. Changing the pattern only changes what you see and edit (the order list stays as it is); while a pattern plays, the new pattern carries on from the same row at the same speed and tempo. |
| **Song** | Arrangement view of the order list (up to 128 slots): add/delete slots, pattern per slot, tempo, play pattern or song. A song keeps playing when you change screens. |
| **File** | New Song, Open, Save, Save As (SD browser, on-screen keyboard), **Info** (file size, used sample slots, sample list with number, name and size; names can be renamed, up to 22 characters), Clear Song (samples stay) and **Export WAV**. Patterns that are not in the order list are saved too. |
| **Sample Load** | Loads WAV files into the 31 sample slots (converted to 8-bit mono), with Add, Import, Delete, Delete Unused, Copy/Paste and Rename. |
| **Sample Edit** | The stock Polyend sample editor on the current sample: Start/End/Zoom selection, Undo, Preview/Apply, a playback line, and the effects Normalizer, Crop, Reverse, Amplifier, Overdrive, Delay, Bitcrusher, Chorus, Flanger, Equalizer, Limiter, Compressor, Fade In, Fade Out and Octave (up/down, Preview, Apply, Restore). |
| **Sample Play** | The sample header: volume, finetune, 1-Shot / Forward loop, loop start, loop end and length, with the loop markers on the waveform, live loop editing while a pad is held and a playback line. |
| **Sample Rec** | The stock recorder (sources, gain, monitor, crop, undo). **To slot** records into the first free sample slot, **Save** writes a WAV. |
| **Config**, **Master** | The stock settings screens and the Master screens (Master has only the volume; Config has no MIDI section; **Info > About** credits the ProTracker and Polyend sources, **Extras** runs extras from the SD card). |

Hold **Instr** in the sample editor or the sample parameters to pick another sample with the encoder.

### Export to WAV

**File > Export WAV** renders the song from position 0 until it ends or loops (at most 15 minutes) to a 16-bit 44.1 kHz stereo WAV in `/Mod/Export`, named after the song. "Please wait while exporting..." and the progress in percent are shown while it renders.

The **Sample Rec** screen records from the inputs as before; after recording, **Save** writes a WAV to `Recordings/` and **To slot** puts the recording (8-bit mono, channels averaged, cut at 65534 bytes) in the first free sample slot of the song under the name you type. Neither WAV import nor recording resamples, so a 44.1 kHz recording plays high at C-3.

Details of every screen are in [`docs/protracker.md`](docs/protracker.md).

### Extras

Extras are small programs that you copy to the SD card and run from the Config menu, without reflashing the firmware. They are how the Tracker can do things that are not tracking: visuals and demoscene-style effects that play their own music, tools such as an Amiga ASCII art editor, even small games. Each extra is one `.ptextra` file, and the firmware only contains the loader.

**Running one.** Copy the `.ptextra` files to `/Extras` on the SD card (the folder is made the first time you open the menu), then go to **Config > Extras**, pick a file with the jog wheel or Up/Down and press **Run**. The extra takes over the whole screen. A song that is playing is stopped first and your song is never touched.

**Two kinds.**
* *Show extras* (visuals and music) only watch: they can play their own music (a .mod packed into the file, played by the ProTracker replayer from separate memory and available to the extra for syncing effects), and **Shift** ends them.
* *Interactive extras* (built with the `INPUT` flag, host API 3) also get every button, pad and the jog wheel, and can save files. They are left with **Shift+Pattern** (hold Shift, press Pattern). Switching the Tracker off while one runs lets it save its work first.

**Making one.** An extra is a single C file compiled to small position-independent ARM code that draws through a host API. [`extras-sdk/`](extras-sdk) has the API header, a builder and an example (`examples/oldskool.c`: rotozoomer, copper bars, vector-ball cube and a sine scroller, synced to its own chiptune); see [`extras-sdk/README.md`](extras-sdk/README.md). Extras run with the firmware's own rights, so only use files from people you trust.

**On the original Tracker.** Extras built without the `IMX_ONLY` flag run on the original Tracker: their code and bss (at most 32 KB) run from the internal RAM, and their working RAM (up to 384 KB) is the same as on the Tracker+. Extras marked `IMX_ONLY` (more than 32 KB of code) are refused with "Needs a Tracker+ or Mini". There is no room for a second module in the original Tracker's memory, so an extra's music borrows the last 2.125 MB of the sample memory while it runs. The song is never touched; the only thing that can be in the way is a long unsaved recording on the **Sample Rec** screen, and then the extra is refused with "Save the recording first". The sample editor reloads its sample when you open it again, so nothing is lost there.

Four extra colour themes (ProTracker, Workbench, MonoGreen, MonoAmber) are in [`themes/`](themes); copy them to `/Themes/` on the SD card. A pixel font, `fonts/PixelAmiga.ptfont`, goes in `/Fonts/`.

## Repository structure

```text
.
├── Makefile                # Top-level build (make original)
├── version.mk              # Version and build number
├── core/                   # Application, audio engine, UI
│   ├── protracker/         # Pure C++ .mod model and replayer (no hardware dependencies)
│   └── interface/protrackerMode/   # The ProTracker screen
├── platforms/mk66/         # Original Tracker (MK66) HAL, drivers and linker script
├── synth/                  # PolySynth headers and precompiled libraries (see License)
├── util/                   # Shared utility headers
├── extras-sdk/             # Host API, builder and examples for SD card extras (.ptextra)
├── tests/protracker/       # Host unit tests
└── docs/
```

---

## Notice: Official Support, Warranty & Hardware Disclaimer

> **A Quick Note Before Flashing or Modifying Firmware**
>
> Thanks to the Tracker's isolated bootloader and hardware emergency recovery button (see [Flashing on Hardware & Emergency Recovery](#4-flashing-on-hardware--emergency-recovery)), experimenting with Community Edition builds is very safe. Even if a custom build fails to boot, you can easily re-flash a stable `.ptf` image from your microSD card. That said, we still need to include the standard legal disclaimer just in case:
>
> * **Provided "AS IS" Without Support Obligation**: While the foundation of this repository was originally developed and released by **Polyend**, the **Polyend Tracker Community Edition (CE)** firmware, source code, and any community-developed modifications or plugins are provided **"AS IS"**, without warranty of any kind, express or implied. **Polyend has no obligation to provide official technical support, maintenance, bug fixes, or customer service** for Community Edition firmware or custom builds.
> * **Use at Your Own Risk**: Flashing, modifying, or running custom firmware is done at your own discretion and risk. Polyend is not liable for any data loss, project corruption, malfunction, or hardware damage (including "bricking" a device or issues caused by code modifications) arising from the use of this software.
> * **Out-of-Warranty Repairs Available**: In the unlikely event that something ever goes wrong with your hardware while using custom firmware, it is **not covered under standard warranty**. However, **Polyend is always happy to help get your instrument back up and running through its official out-of-warranty repair service** (standard service, parts, and shipping fees apply. See [How to Contact Polyend Customer Support](https://backstage.polyend.com/t/how-to-contact-the-polyend-customer-support/15510)).

---

## Building Firmware

### 1. Prerequisites
* **[GNU Arm Embedded Toolchain `10.3-2021.10`](https://developer.arm.com/downloads/-/gnu-rm)**:
  * Direct official downloads from Arm:
    * **Linux (`x86_64`)**: [`gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2`](https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2)
    * **Linux (`aarch64` / ARM64)**: [`gcc-arm-none-eabi-10.3-2021.10-aarch64-linux.tar.bz2`](https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-aarch64-linux.tar.bz2)
    * **macOS (`x86_64` / Apple Silicon via Rosetta)**: [`gcc-arm-none-eabi-10.3-2021.10-mac.tar.bz2`](https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-mac.tar.bz2)
    * **Windows (ZIP)**: [`gcc-arm-none-eabi-10.3-2021.10-win32.zip`](https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-win32.zip)
  * Ensure `arm-none-eabi-gcc` is on your `PATH`, extract the toolchain into `./agt/10.3/`, or pass `TOOLCHAIN=/path/to/arm-none-eabi-` to `make`.
* `make` (for building firmware) and `python3` (used by the `make bump-*` version helpers; standard library only).

### 2. Build Commands
From the repository root:

```bash
make original   # -> build/PolyendTracker_CE_0.9.31.ptf
make clean

# Host tests for the ProTracker core (needs only g++):
cd tests/protracker && g++ -std=c++17 -O1 -g -Wall -Wextra -fsanitize=address,undefined \
  -I../../core/protracker test_protracker.cpp ../../core/protracker/ptModule.cpp \
  ../../core/protracker/ptReplayer.cpp ../../core/protracker/ptTables.cpp \
  ../../core/protracker/ptSamples.cpp -o /tmp/pt_test && /tmp/pt_test
```

### 3. Version Management (`version.mk`)
All firmware version numbers are defined in [`version.mk`](version.mk). The **Build** identifier displayed on the hardware under **Config > Firmware > Build** is automatically populated from the short Git commit hash (`git rev-parse --short=7 HEAD`):

```bash
# Show current version, Git build hash & output filenames
make version

# Increment patch version (e.g. 1.0.0 -> 1.0.1)
make bump-patch

# Increment minor version (e.g. 1.0.x -> 1.1.0)
make bump-minor
```

### 4. Flashing on Hardware & Emergency Recovery

1. Copy the generated `.ptf` file from `build/` (`PolyendTracker_*.ptf`) to the `/Firmware/` folder on your Tracker's microSD card.
   * Keep the `.ptf` filename at 31 characters or fewer.
2. On the device, open **Config > Firmware > Firmware update**, select the `.ptf` file, and confirm.

> **Bootloader Resilience & Emergency Firmware Recovery**:
> * The Polyend Tracker bootloader is isolated from the application firmware:
>   * Do not modify the flash `ORIGIN` address in the linker scripts of `platforms/mk66`.
> * **Emergency Recovery**: If a custom firmware build ever hangs or fails to boot into the UI, you can always recover your device:
>   1. Place a known-good, stable `.ptf` firmware file for your device inside the `/Firmware/` folder on your microSD card (ideally as the only `.ptf` file in `/Firmware/`).
>   2. Insert the microSD card into your Tracker and power it on.
>   3. Use a paperclip or SIM-eject pin to press the **recessed hardware Reset / Emergency Bootloader pinhole button** (see the Polyend manual for where it is on your unit). The hardware bootloader will automatically pick up the `.ptf` file from `/Firmware/` and flash it.

---

## Documentation

* [ProTracker mode](docs/protracker.md)
* [Firmware architecture and developer gotchas](docs/developer_guide.md) (written for the full upstream firmware; parts no longer apply)
* [Custom Themes & Fonts](docs/custom_themes_and_fonts.md)

## Upstream and license

Based on [polyend/tracker-ce](https://github.com/polyend/tracker-ce). See the upstream project for the stock firmware, other devices and its community. The license is unchanged: MIT with a Wholesale Commercial Clone Restriction (see [`LICENSE`](LICENSE)), the precompiled PolySynth/PolyDSP libraries have their own terms ([`synth/lib/LICENSE-PROPRIETARY.txt`](synth/lib/LICENSE-PROPRIETARY.txt)), and third-party components are listed in [`NOTICE.md`](NOTICE.md).
