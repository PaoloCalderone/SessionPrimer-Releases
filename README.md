# SessionPrimer

Turn stems into a session or move a project from one DAW to another. SessionPrimer works locally on your Mac and leaves the originals untouched.

**[Download for macOS](https://github.com/PaoloCalderone/SessionPrimer-Releases/releases/latest/download/SessionPrimer-macOS.dmg)** · [Try the interactive demo](https://sessionprimer.paolinosound.com/#standalone) · [All releases](https://github.com/PaoloCalderone/SessionPrimer-Releases/releases)

<p align="center">
  <a href="https://sessionprimer.paolinosound.com/#standalone"><img src="images/review.png" width="700" alt="Review showing color-coded vocal, drum, bass and music waveforms with mute and solo controls"></a>
</p>

## From import to a new session

1. **Import** — Drop in audio files, a folder or a supported DAW project.
2. **Review** — Listen to the tracks, edit names and check groups and colors.
3. **Open in DAW** — Pick an installed DAW and version, then click **Create Session**.

<p align="center">
  <img src="images/import.png" width="48%" alt="Import area for audio, folders and DAW projects">
  <img src="images/open-in-daw.png" width="48%" alt="Open in DAW with Logic Pro 13.0 selected and track renaming and grouping enabled">
</p>

## What's new in [0.4.4 · Build 23](https://github.com/PaoloCalderone/SessionPrimer-Releases/releases/tag/v0.4.4)

Missing audio errors identify the affected track and file. SessionPrimer checks for newer builds of the same version and can request a new LUNA session if the setup window is missing.

LUNA 2.0.3 briefly takes focus for group names and track colors. Cubase, FL Studio and Logic may also take focus during import.

## Previous release: [0.4.2](https://github.com/PaoloCalderone/SessionPrimer-Releases/releases/tag/v0.4.2)

- **Cubase 15** reads static mute and fader settings from CPR projects. SessionPrimer retries folder selection if the dialog stalls.
- **REAPER** preserves folder groups, mute states, gain and supported volume envelopes.
- **FL Studio** keeps separate levels and mute states for clips sharing a Playlist lane.
- **LUNA** briefly takes focus for custom group names and returns it before the final check.

## Compatibility

The original 42 conversions between **Ableton Live, Cubase, FL Studio, Logic Pro, LUNA, Pro Tools and REAPER** completed with the test projects on one Mac. Each pair saved at least once in Build 23 testing. On the last attempt, 40 passed, Cubase took focus importing from Live, and an unsaved document blocked a repeat import from Pro Tools into Logic. The Logic Pro, LUNA and Pro Tools examples used accompanying transfer files.

Results depend on the project and DAW version. Plug-ins, instruments, routing and automation may transfer only partially or be omitted. Some volume automation is rendered into the audio.

## Install on Mac

Requires **Apple silicon and macOS 13.5 or later**. Open the DMG and drag **SessionPrimer** into **Applications**.

This build is not notarized. If macOS blocks first launch, verify that you downloaded it from this repository and trust the app before choosing **Open Anyway** in **System Settings → Privacy & Security**.

No account required. [Privacy policy](https://sessionprimer.paolinosound.com/privacy.html)
