# Bloat-Wave

A one-record DJ deck drawn in wobbly ink, with 3D waves that move to the music you play. The look takes its cue from the scribbled, ink-blot animation of *Spider-Man: Across the Spider-Verse*, but all the artwork is original.

**[▶ Open the deck](https://vishnu-cyber-blip.github.io/Bloat-Wave/)** · works in any modern browser, on a computer or a phone

![The deck playing in City night mode, with the waves rising and falling to the music](docs/screens/deck-live.gif)

## What it does

The top part of the screen is a landscape of black-and-white waves. Each wave's height is how loud one range of pitches is right now: bass in the middle, higher sounds out towards the edges. New sound rolls in at the front and drifts back into the distance, so you see the last few seconds of the song as a moving terrain. Silence stays flat.

The bottom part is the deck: one record that turns while a song plays, the controls, and the song list.

## Features

**Playing music**
- 14 Ilaiyaraaja songs sung by S. P. Balasubrahmanyam, played through Spotify: Ilaya Nila, Sundari, Nilaave Vaa, Sangeetha Megam, Mannil Indha, Valaiyosai, Keladi Kanmani, Kaathalin Deepam Ondru, Rakkamma, Enna Saththam Indha Neram, Panivizhum Malar Vanam, Unna Nenachen, Ithu Oru Ponmalai and Madai Thiranthu
- Three built-in tunes, generated in the browser, so there's always something to play
- Add your own audio files (MP3, WAV, M4A, OGG, FLAC). They stay on your device
- Paste any Spotify song, album or playlist link into the crate
- Play, pause, skip, seek, volume, crossfade and a "play next" queue

**The record**
- Spin it by hand: drag anticlockwise to rewind, clockwise to wind forward
- A slow turn moves like real vinyl. A fast spin winds further, and a flick glides back to normal speed
- Real scratch sound on built-in tunes and your own files
- Its edge ripples with the sound, and it flips over when the song changes

**Waves that follow the music**
- Height follows loudness, so loud parts of a song stand taller than quiet ones
- Held notes stay up and beats add a small lift
- Measured against test sounds: a rising pitch moves the hill across the screen, a kick drum pumps the middle, and silence stays flat

**Settings**
- Wave feel presets: Balanced, Soothing, Silky, Punchy, Wild
- Sliders for smoothness, soothing, pop, height, travel speed and sensitivity
- Bass, middle and treble, playback speed, crossfade length, and what happens when a song ends
- Record speed (33, 45 or 78 rpm), winding distance, edge reaction and scratch on or off
- Three modes: Light, City night (neon) and True dark (a dim, calm deck under the same neon waves)
- Four colour sets: Neon, Ember, Ocean, Acid
- Glow, line wobble, sky colour, ink spots and level meters
- Everything is saved in your browser

**Phones**
- A stacked layout made for one hand, with songs in the crate
- Kept clear of the iPhone notch and home bar
- Plays with the silent switch on and keeps the screen awake while playing
- Play, pause and skip from Control Center
- Add it to your home screen to use it like an app

## Screenshots

| Light | City night | True dark |
|---|---|---|
| ![Light mode](docs/screens/deck-light.png) | ![City night mode](docs/screens/deck-city-night.png) | ![True dark mode](docs/screens/deck-true-dark.png) |

![The settings panel open beside the deck, with the Punchy wave preset chosen](docs/screens/settings.png)

| Phone, light | Phone, City night | Phone, crate |
|---|---|---|
| ![Phone in light mode](docs/screens/phone-light.png) | ![Phone in City night mode](docs/screens/phone-city-night.png) | ![The crate on a phone](docs/screens/phone-crate.png) |

## How to use it

1. Open the deck and press play, or pick a song.
2. Drag the record to rewind or wind forward. Click it to play or pause.
3. Open **Settings** to change the waves, the sound and the look.
4. Open **Crate** to add your own songs or paste a Spotify link.

**On an iPhone:** open the link in Safari, then tap **Share → Add to Home Screen**. Opening the file from WhatsApp or Files won't work, because those previews don't run the page.

## Spotify and the waves

Spotify doesn't let other websites read its sound, so the waves can't hear a Spotify song directly. There are three ways around that:

| Way | How | Good to know |
|---|---|---|
| Your own files | **Crate → Add audio files** | Most accurate waves, full songs and real scratching |
| Microphone | Choose **Use microphone** when a Spotify song plays | Use speakers, not headphones. Room noise moves the waves too |
| Share the tab | Choose **Share this tab** with tab audio on | Chrome or Edge on a computer only |

Without Spotify Premium, the Spotify player may only play 30-second previews.

## Limits

- Music stops when an iPhone locks or you switch apps, because Safari pauses the sound engine the waves use.
- Bass, treble, playback speed and crossfade only change built-in tunes and your own files. Spotify keeps its own sound.
- Songs from Apple Music can't be added, because they're copy-protected.
- The waves need WebGL 2: iOS 15 or later, or any recent desktop browser.

## Run it yourself

It's one file, `index.html`, with no build step.

```bash
git clone https://github.com/Vishnu-Cyber-Blip/Bloat-Wave.git
cd Bloat-Wave
python3 -m http.server 8000
```

Then open `http://localhost:8000`. The microphone only works on `localhost` or an `https` address.

## How it's built

- Plain HTML, CSS and JavaScript in one file
- **Sound analysis:** Web Audio API and a hand-written FFT, split into 32 pitch ranges
- **Waves:** WebGL 2, with each sound reading written into a scrolling height map
- **Deck:** drawn on a 2D canvas with brush strokes that are redrawn slightly differently a few times a second, for the hand-animated feel
- **Spotify:** the official Spotify embed player

## Notes

The songs belong to their rights holders. This project only links to them on Spotify and includes no recordings. It isn't affiliated with Sony, Marvel or Spotify.
