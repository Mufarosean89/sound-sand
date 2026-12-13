# How the Chladni player works

This page is one file: `index.html`. It holds the HTML, the CSS and all the
JavaScript. It makes no network calls except to load fonts. The song stays in
the browser. Nothing is uploaded.

## Files

| File | Use |
| --- | --- |
| `index.html` | The whole app. |
| `WHAT LOVE DOES(1).mp3` | A test song. The page does not load it by itself; you open it with the file picker. |
| `README.md` | This document. |

## What you see

- A square canvas (the plate), 1:1. The CSS width sets the pixel size.
- A readout under the plate: mode, peak frequency, state.
- Three control groups: **Your music**, **Test tone**, **Plate**.

## The plate picture

The app shows sand on a vibrating plate. You can pick a square plate or a round
one with the **Square** and **Round** buttons. The app uses a model of a plate,
not a real one.

Both shapes have 45 modes. A mode is one way the plate can shake. Each mode is
a grid of 128 × 128 cells, built once at start and reused every frame.

### Square plate

A mode has two whole numbers, `n` and `m`, with `n < m`. The app builds every
mode with `m` from 1 to 9, which gives 45 modes. The list is sorted by
`n² + m²`, because that value grows with the frequency of the mode. In each
cell the shape is:

```
cos(n·π·x) · cos(m·π·y) − cos(m·π·x) · cos(n·π·y)
```

### Round plate

A mode has `n`, the number of nodal diameters, and `m`, the ring number. The
shape is:

```
J_n(z · r) · cos(n · θ)
```

`J_n` is the Bessel function, `r` and `θ` are the polar position of the cell,
and `z` is a zero of `J_n'`. The derivative zero puts the rim of the plate at a
place where it moves most, as a free rim does.

The app finds these zeros itself at start: it scans `J_n'` for sign changes and
bisects each one. It takes the first 8 zeros for `n` = 0 to 7, sorts all of
them by `z`, and keeps the first 45. A higher `z` means more rings, so the list
is also a list from low to high pitch. Bessel values come from the power
series, which is accurate enough here because `x` stays below 30.

Grains stay on the disc. A grain that leaves the rim comes back inside by the
amount it went out, as a mirror would send it back, so no sand piles up on the
rim. The corners of the square picture are always empty.

The Bessel figures are weaker than the square ones on average, about a fifth of
the strength. The app scales every round mode by one common factor so both
shapes move the sand at the same speed.

### From mode to frequency

Mode `k` (0 to 44) gets a nominal frequency on a log scale, for both shapes:

```
FMIN = 90 Hz, FMAX = 3200 Hz
modeFreq[k] = 90 · (3200/90)^(k/44)
```

This is a stand-in. It makes low modes land near low notes and high modes near
high notes, the way a real plate behaves. The order is not an exact physical
law.

### Sand movement

1. The app mixes the active modes into one field: for each mode it adds
   `weight[k] · grid[k]` to every cell.
2. `norm = 1 / sqrt(sum of weights + 0.5)` keeps the field at a steady size
   whatever the sound level.
3. Each grain takes the absolute field value `a` at its cell. The step size is
   `s = gain · a + floorJ`, where `gain = (song ? 0.12 : 0.05) · shake · norm`
   and `floorJ = 0.0006` while any mode is active (else 0).
4. `s` is capped at `0.2` of the plate width for a song and at `0.06` otherwise.
   Without a cap, rare big values fling grains across the plate.
5. The grain moves by a random amount in each axis: `± s/2`. When a grain hits
   an edge it reflects back.
6. Grains that do not move much gather on the zero lines, because the field is
   zero there. That is why lines appear: the plate shakes a lot away from the
   lines and the sand leaves those places.

The floor term gives a faint jitter everywhere. It keeps the sand from freezing
solid when the sound stops.

### Drawing the sand

The app draws the sand into one image, so 60000 grains cost one canvas call.

- Each grain adds 45 to its pixel and to the three pixels to its right, below
  and below-right. That small split stops single grains from flickering.
- Values stop at 255. A dark cell means no sand. A bright cell means many
  grains.
- Pixel colour comes from a palette of 256 entries. Entry `i` blends the plate
  colour `#14181a` toward the sand colour with weight `(i/255)^0.8`.
- The canvas is resized to `CSS width × device pixel ratio` (ratio capped at 2),
  kept between 360 and 900 pixels. A `ResizeObserver` and the `resize` event
  run the resize, so the sand stays sharp on phones and desktops.

### Colour

Each of the three figures of a song has its own palette, so you can see which
band draws which line.

- The hue of a figure comes from its band index: `hue = 360 · k / 44`. Low
  bands start at red and the hue sweeps the full circle as the pitch rises.
- Each frame the hue moves 0.04 of the way to the new target, so the colour
  does not jump when the figure changes.
- A cell takes the colour of the figure with the largest `|weight · grid|`
  there. This map (`owner`) is rebuilt only in song mode.
- With no song, one palette is used. The hue follows the loudest band, and the
  default is amber (hue 38).

## The three sound sources

`kind` holds the current source: `none`, `tone` or `song`. Only one runs at a
time. Every start calls `stopSources()` first.

### Audio graph

```
song:  BufferSource (loop) → Analyser → speakers
tone:  Oscillator (sine)   → Gain 0.18 → Analyser → speakers
```

The audio context is made on the first user action, because browsers block
sound before a click or a tap. `ensureAudio()` also resumes a suspended
context.

The analyser has `fftSize = 8192` (4096 values) and
`smoothingTimeConstant = 0.55`, so the spectrum is already a little smooth.

### Bands

The 45 modes get 45 bands. Band `k` covers the analyser bins within ±4% of
`modeFreq[k]`. Each frame the app takes the largest value in that range, so one
strong tone fills the band.

### Song mode

1. **Average.** Each band is averaged over about 0.3 s:
   `blend = 1 − exp(−dt/300)`, and `dt` is capped at 200 ms so a stall does not
   jump the average.
2. **Pick.** A new figure is picked only when 1 s has passed (`HOLD = 1000`) and
   some band is louder than 0.15. The app keeps the three loudest bands that are
   at least 2 bands apart (`GAP = 2`). The three figures get weights 1, 0.4 and
   0.2. The pick is held for the full second, so the sand has time to move onto
   the new lines.
3. **Mix.** Weights ease to the held values at `rate = 0.3` per frame, so the
   plate changes over inside the second.
4. The sand uses the faster cap (0.2) and the larger gain (0.12), because it has
   only one second to settle.

### Tone mode

The slider sets a frequency between 90 Hz and 3200 Hz on a log scale. A sine
wave plays at that frequency, and its level goes to the analyser.

Every frame the app reads all 45 bands and divides them by the loudest one. A
band shows only if it is above 0.72 of the loudest; then it scales to full:

```
rel = value / loudest
weight target = rel > 0.72 ? (rel − 0.72) / 0.28 : 0
```

This gate keeps a pure tone from exciting many neighbouring modes, so you get
one clear figure. Weights ease with `rate = 0.25`.

### Idle preview

With no source, the plate slowly steps through six showpiece modes (band
numbers 4, 11, 19, 27, 36 and 14), one every 7 s. Weights ease very slowly
(`rate = 0.03`), so the figure seems to grow into place.

### Pause

The Pause button suspends the whole audio context. The song keeps its position.
The plate then holds still and the state reads `paused`. The button works only
in song mode.

### Save a video

After a song is loaded, **Record video** saves the moving plate and the song as
one video file.

1. The app starts a new `BufferSource` with `loop = false` and plays the song
   once from the start, so the video has the whole track.
2. It captures the canvas at 30 frames a second with `canvas.captureStream(30)`.
3. It takes the sound after the analyser through a `MediaStreamAudioDestinationNode`,
   so the file gets exactly what you hear.
4. A `MediaRecorder` writes the video. It asks for MP4 (H.264 and AAC) first.
   Chrome 126+, Edge and Safari write MP4. Firefox writes WebM, so the file then
   ends in `.webm`.
5. The recorder stops by itself shortly after the song ends. You can stop early
   with **Stop and save**.
6. The file downloads as `<song name> - Chladni figure.mp4`, and the song goes
   back to its usual loop.

The plate is made even in width before the record starts, because H.264 needs
even sides. The Pause and tone buttons are off while it records.

## Reading the numbers

Every 8th frame the readout updates:

- **mode** names the mode of the strongest band, for example `mode 2, 7`. On a
  square plate that is `n, m`. On a round plate it is the number of nodal
  diameters and the ring number. It shows `–` when no band is above 0.03.
- **peak** repeats that mode's nominal frequency, for example `≈ 537 Hz`. It is
  a label for the mode, not a measured pitch.
- **state** is `preview`, `tone`, `playing` or `paused`.

The readout names only the strongest figure. In song mode the other two figures
have their own colours but no label.

## Controls

| Control | Range | Effect |
| --- | --- | --- |
| Square / Round | buttons | Switches the plate shape and clears the averages, so the new figure starts empty. |
| Load a song | audio file | Reads the file, decodes it, and plays it in a loop. The song stays on your machine. |
| Pause | button | Suspends or resumes the audio context in song mode. |
| Record video | button | Plays the song once and saves the plate and the sound as a video file. |
| Play tone | button | Starts or stops a sine at the slider frequency. |
| Frequency | 0–1000 on the slider | Maps to 90–3200 Hz on a log scale. The slider starts at 500, which is about 537 Hz. |
| Shake | 20–300 | Becomes 0.2× to 3.0× and scales the grain step. |
| Sand | 10–60 | Number of grains, in thousands, up to 60000. |

## Loading a song

1. The file picker sends the file to a `FileReader`.
2. `readAsArrayBuffer` reads it.
3. `decodeAudioData` turns it into raw audio. The promise form is the only path,
   so a slow decode cannot start two sources.
4. The app stops the old source, starts a looping `BufferSource`, and resets the
   averages and the hold.
5. Errors show a short message in the status line. MP3, WAV, OGG and M4A work
   in most browsers.

## Limits you should know

- The model is a picture of a plate, not a simulation of a real one. The mode
  order and the frequency scale are approximations.
- The round plate shows only the modes of the first 8 Bessel orders and the
  first 8 zeros, and it uses the same frequency scale as the square plate.
- A switch of shape keeps the music playing but drops the current figure.
- One song at a time. No seek bar, no volume control. The tone plays at gain
  0.18 and songs play at their own level.
- The video shows only the plate, at the canvas size, not the whole page. It
  needs `MediaRecorder` and canvas `captureStream`. Firefox saves WebM instead
  of MP4.
- The readout names one figure, not all three.
- A busy mix can make the sand look dusty, because three figures overlap. A
  track with strong low notes often shows one bold line more than three.
- The page needs a modern browser: `AudioContext`, `requestAnimationFrame`,
  `ResizeObserver` and canvas `ImageData`.
- It also loads three fonts from Google Fonts. Without a network the page still
  works, with system fonts.

## Hosting

`index.html` at the site root is all Vercel needs. No build step, no settings.
