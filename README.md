# luna-jazz-chord-lab
Interactive jazz chord progression, voicing, comping, walking bass, and MIDI drum groove Add On for Universal Audio LUNA.
# Jazz Chord Lab for Universal Audio LUNA

A custom **Universal Audio LUNA Add On** for auditioning jazz voicings, generating authentic comping rhythms and walking bass lines, building custom chord charts, and inserting bar-quantized MIDI progressions and jazz drum grooves directly onto your LUNA timeline.

---

## Features

- **12-Key Jazz Progression Library**: Includes Major `ii–V–I–I` (with 2-bar tonic resolution), Minor `ii–V–i–i`, Turnarounds (`I–vi–ii–V`), Rhythm Changes (A-section), Coltrane Cycles, Modal Vamps, and Bill Evans–inspired progressions (*Autumn Leaves* cycle, *Peace Piece* ostinato, *Waltz for Debby* turnaround).
- **Custom Chord Chart Parser**: Type bar-separated chord changes (e.g., `Dm9 | G13 | Cmaj9 | A7alt` or `Fm7 Bb7 | Ebmaj7 Abmaj7`) supporting 7th, 9th, 11th, 13th, `m7b5`, `dim7`, `sus4`, altered dominants (`b9`, `#9`, `#11`, `b13`, `alt`), and slash bass notes.
- **Jazz Voicing Engine**:
  - **Bill Evans Rootless (Type A & Type B)** with smooth voice-leading
  - **Quartal / "So What" Voicings**
  - **Inner-Voice Chromatic Motion**
  - **Locked-Hands / Red Garland Block Chords** (melody doubled an octave below with four-way close harmony)
  - **Drop 2 & Upper-Structure Triads**
- **Rhythmic Comping & Feel**:
  - Patterns: *Charleston Comp*, *Red Garland Syncopated Comp*, *Bill Evans Lyrical Anticipation*, *Waltz / 3-Feel*, *Bossa / Latin Groove*, *Broken Chord / Arpeggio*, and *Grace-Note Piano Roll*.
  - Adjustable **Note Gate / Staccato**, **Swing Feel (50%–66%)**, and **Velocity Dynamics**.
  - Optional **Walking Bass Line** generator with root, fifth, chord-tone steps, and chromatic approach notes.
- **Built-In Jazz Drum Groove Generator**: Routes General MIDI drum patterns (Swing Ride, Pedal Hi-Hat on 2 & 4, Feathered Kick, and Rimshot accents) to a dedicated Drum Instrument track on **MIDI Channel 10**.
- **Seamless LUNA Integration**:
  - **Spacebar** starts and stops live MIDI auditioning.
  - **Dynamic Playhead Bar Snapping** inserts MIDI clips cleanly on Beat 1 of your current playhead bar.
  - **4x Loop Insertion** automatically writes a full 16-bar chorus when Loop mode is active.

---

## Installation

1. Download **`jazz-chord-lab.lunaaddon`** from the [Releases](../../releases) page.
2. Unzip/extract the archive into your LUNA **Add Ons** directory:
   - **macOS**: `/Library/Application Support/Universal Audio/LUNA/Add Ons/jazz-chord-lab`
   - **Windows**: `%ProgramData%\Universal Audio\LUNA\Add Ons\jazz-chord-lab`
3. Restart **LUNA**, open any session, and launch **Add Ons > Jazz Chord Lab** from the top menu bar.

---

## Quick Setup in LUNA

1. Create an **Instrument** track for your harmony instrument (e.g., Ravel, Waterfall B3, Shape, or any third-party piano/synth) and select it under **Chord Track**.
2. *(Optional)* Create a second **Instrument** track with a General MIDI drum kit (such as **UA Shape** or **Apple DLSMusicDevice**) and select it under **Drum Track**.
3. Pick a key, progression (or type a custom chart), voicing, and comping pattern.
4. Press **Spacebar** to audition live, or click **Insert Progression** to drop bar-locked MIDI clips right at your playhead.

---

## Acknowledgments & License

Built with the `@uaudio/luna-builder-sdk` and `luna-ui-kit` by Universal Audio (governed by the Apache License, Version 2.0 and Supplemental Terms for LUNA Builder SDK).
