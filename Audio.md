# Audio

## Overview

The audio system in **Alex Kidd in Miracle World** is designed around the sound capabilities of the Sega Master System hardware. The console uses a Programmable Sound Generator (PSG) based on the **Texas Instruments SN76489** sound chip.

The game relies on simple but effective chiptune compositions and sound effects that are optimized for the limited number of available audio channels. Music tracks are short, loopable sequences intended to play continuously during gameplay without noticeable interruptions.

The soundtrack was composed by Tokuhiko Uwabo, one of Sega's most prominent early composers. The music became widely recognized due to the game's popularity and its inclusion as a built-in title on many Master System consoles.

The audio system is responsible for:

- Background music playback
- Sound effects triggered by gameplay events
- Short jingle sequences (level start, item collection, victory, etc.)
- Boss encounter audio cues
- Game state transitions (game over, ending)

---

## Hardware Architecture

The Sega Master System audio hardware is built around the **SN76489 PSG**. This chip provides a simple but flexible sound synthesis system.

### Channel Configuration

The PSG includes **four independent channels**:

| Channel | Type | Description |
|-------|------|-------------|
| Channel 1 | Tone | Square wave generator used for melody |
| Channel 2 | Tone | Square wave generator often used for harmony |
| Channel 3 | Tone | Square wave generator typically used for bass |
| Channel 4 | Noise | Noise generator used for percussion and sound effects |

### Tone Generation

Each tone channel produces a **square wave** with programmable frequency and attenuation.

Main parameters:

- Frequency divider
- Volume level (16 attenuation levels)
- Channel enable/disable

The noise channel can operate in two modes:

- Periodic noise
- White noise

These are primarily used for:

- Percussion sounds
- Environmental effects
- Impact sounds

---

## Audio Driver

The game uses a lightweight audio driver that manages playback of music patterns and sound effects.

The driver performs the following tasks:

- PSG register updates
- Music pattern sequencing
- Sound effect prioritization
- Channel allocation management
- Loop handling

### Playback Method

Music data is typically stored as **pattern-based sequences** composed of note instructions.

Each instruction may include:

- Note pitch
- Note duration
- Channel assignment
- Volume changes
- Effect commands

During gameplay, the driver updates PSG registers on every frame (usually synchronized with the console’s **VBlank interrupt** at ~60 Hz).

---

## Music System

The music engine uses short repeating loops to reduce ROM usage and maintain consistent background playback.

### Track Structure

Music tracks are typically organized into:

1. **Intro segment**
2. **Main loop**
3. **Optional transition sections**

Example structure:

Track
├── Intro Pattern
├── Loop Pattern A
├── Loop Pattern B
└── Loop Pattern A (repeat)


This approach allows longer-feeling music using minimal data.

---

## Music Tracks

The game includes several distinct music tracks that correspond to gameplay states.

| Track Name | Usage |
|-----------|------|
| [Title Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/01-Title-Screen.wav) | Main menu and title screen |
| [Level Start](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/02-Level-Start.wav) | Played at the start of each level |
| [Main Stage Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/03-Main-Theme.wav) | Default overworld gameplay |
| [Underwater Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/04-Underwater.wav) | Swimming sections |
| [Sukopako Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/05-Sukopako-Motorcycle.wav) | Motorcycle vehicle stages |
| [Janken Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/06-Janken.wav)| Rock–paper–scissors boss encounters |
| [Peticopter Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/07-Peticopter.wav) | Helicopter vehicle stages |
| [Castle Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/08-Castle.wav) | Castle and dungeon areas |
| [Ending Theme](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/09-Ending.wav) | Played after completing the game |
| [Game Over](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/10-Game-Over.wav) | Played when the player loses |

All tracks are optimized for the **three tone channels + one noise channel** limitation.

---

## Sound Effects

Sound effects are triggered by specific gameplay events.

### Common Sound Effects

| Event | Description |
|------|-------------|
| [Jump](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/01-Jump.wav) | Short tone sweep |
| [Punch](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/02-Punch.wav) | Impact sound |
| [Coin collection](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/03-CoinCollection.wav) | Short melodic jingle |
| [Coin block](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/04-Coin-Block.wav) | High-pitched chime with a bright star-like tone |
| [Block break](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/05-Block-Break.wav) | Deep heavy thud |
| [Life taken](https://github.com/Alanium007/Alex-Kidd/blob/main/Audios/06-Life-Taken.wav) | Short descending sad chime |
| Enemy defeat | Noise burst |
| Vehicle activation | Mechanical tone effect |
| Boss interaction | Jingle trigger |
| Player damage | Low-pitched alert tone |

### Channel Priority

Sound effects can temporarily override music channels.

Typical priority order:

1. Player actions
2. Enemy actions
3. Environmental effects
4. Background music

When a sound effect is triggered, the audio driver may temporarily mute or replace one of the tone channels used by the music system.

---

## Memory Considerations

Because of the limited ROM space available on Master System cartridges, audio data is highly compressed.

Optimization techniques include:

- Pattern reuse
- Short looping segments
- Shared instrument definitions
- Minimal metadata

Music data typically occupies a small portion of the total ROM footprint.

---

## Timing and Synchronization

Audio playback is synchronized with the system’s vertical blank interrupt.

**Frame timing:**

- NTSC systems: ~60 Hz
- PAL systems: ~50 Hz

Each interrupt cycle performs:

- Music pattern advancement
- Note timing updates
- PSG register writes
- Sound effect state updates

This ensures consistent audio playback during gameplay.

---

## Legacy and Influence

The soundtrack of Alex Kidd in Miracle World became one of the most recognizable early Sega game soundtracks.

Key factors contributing to its legacy:

- Memorable main theme
- Effective use of limited PSG channels
- Distinct musical identity for gameplay situations
- Nostalgia among early Sega Master System players

The music has since appeared in:

- Retro game music compilations
- Community remixes
- Modern rearrangements
- Emulated releases of the original game

