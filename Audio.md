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
