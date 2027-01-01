# Jazz Chord Lab for Universal Audio LUNA

A full jazz trio arranging Add On for **Universal Audio LUNA**—auditioning Bill Evans–inspired voicings and comping rhythms, generating idiomatic upright walking bass lines on a dedicated Bass track, routing Channel 10 jazz drum grooves, and inserting bar-quantized MIDI clips straight onto your timeline.

---

## What's Inside

- **12-Key Song Forms & Progressions**:
  - **Core Cadences**: Major `ii–V–I–I` (2-bar tonic resolution), Minor `ii–V–i–i`, Turnarounds (`I–vi–ii–V`), Coltrane Cycles, and Modal Vamps.
  - **12-Bar Blues**: Major Jazz Blues (with `#IVdim7` passing harmony and turnaround) and Minor Jazz Blues (`bVI7` to `iim7b5–V7alt`).
  - **Four Full 32-Bar Standard Forms**: Rhythm Changes (`AABA`), Autumn Leaves (`AABC`/`ABAC`), All The Things Cycle (`AABA`), and Take The A-Train / `II7#11` (`AABA`) displayed in a bar-numbered 4-bar grid.
- **Custom Chord Chart Parser**: Enter bar-separated changes (such as `Dm9 | G13 | Cmaj9 | A7alt`) supporting extended and altered dominants, diminished/half-diminished chords, sus4, and slash bass notes.
- **Jazz Voicing Engine**:
  - Bill Evans Rootless (`Type A` & `Type B`) with smooth voice-leading
  - Quartal / `"So What"` voicings & inner-voice chromatic motion
  - Red Garland locked-hands block chords, Drop 2, and Upper-Structure Triads
- **Comping Rhythms & Feel**:
  - Patterns include *Charleston*, *Red Garland Syncopated*, *Bill Evans Lyrical Anticipation*, *Waltz / 3-Feel*, *Bossa*, *Broken Arpeggio*, and *Grace-Note Roll*.
  - Real-time controls for **Note Gate**, **Swing Feel (50%–66%)**, and **Velocity Dynamics**.
- **Dedicated Trio Track Routing**:
  - **Chord Track**: Receives harmony voicings independently.
  - **Bass Track**: Receives idiomatic walking bass lines constrained to the acoustic upright range (`E1–D3` / MIDI `28–50`) with smooth stepwise motion and chromatic approach notes, plus **GM Acoustic Bass (Program Change 32)** support.
  - **Drum Track (MIDI Ch. 10)**: Receives swing ride, 2 & 4 pedal hi-hat, and feathered kick grooves.
- **LUNA Workflow Controls**:
  - **Spacebar** toggles live MIDI auditioning.
  - **Playhead Bar Snapping** inserts clips on Beat 1 of your current bar.
  - **4x Loop Mode** writes a continuous 4x chorus onto your tracks.

---

## Installation

1. Download **`jazz-chord-lab.lunaaddon`** from the [Releases](../../releases) page.
2. Extract it into your LUNA **Add Ons** directory:
   - **macOS**: `/Library/Application Support/Universal Audio/LUNA/Add Ons/jazz-chord-lab`
   - **Windows**: `%ProgramData%\Universal Audio\LUNA\Add Ons\jazz-chord-lab`
3. Restart **LUNA**, open a session, and choose **Add Ons > Jazz Chord Lab** from the top menu bar.

---

## Trio Setup in LUNA

1. Create three **Instrument** tracks named **Piano** (or Organ), **Bass**, and **Drums**.
2. Load your preferred instruments (such as **Ravel**, **Waterfall B3**, **UA Shape**, or **Apple DLSMusicDevice**).
3. Match each track in **Jazz Chord Lab's** **Chord**, **Bass**, and **Drum** selectors, pick a progression, and press **Spacebar** to audition or **Insert** to write MIDI clips to your timeline.

---

## License & Attribution

Built with Universal Audio's `@uaudio/luna-builder-sdk` and `luna-ui-kit` under the Apache License, Version 2.0 and LUNA Builder SDK Supplemental Terms.
