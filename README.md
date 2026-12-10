# Paint a Sound

An interactive web app about **analysis and synthesis**: what a spectrogram shows about a sound, what it hides, and what has to be invented to turn a picture back into audio. **Part 1** lets you paint or edit a spectrogram. **Part 2** turns any uploaded image into sound. **Part 3** reads an image as a musical score (notes on a scale and rhythm grid, played by instruments). No model is trained.

## Start here

The site opens on a **Home** tab with a summary of each part and the walkthrough below.

**The idea:** a spectrogram is a picture of a sound (time across, pitch up, brightness for loudness), but it leaves out *phase*, the exact timing of each wave. Without phase a picture can't be turned back into sound. This app lets you hear what has to be invented to fill that gap.

**The three parts**
- **Part 1 · Paint a sound.** Draw or edit a spectrogram and hear it. Choose how the missing phase is filled in (random, aligned, Griffin-Lim, or original phase from a loaded recording) and see how close the sound you hear is to what you drew. This is the core idea: what a spectrogram hides.
- **Part 2 · Image to sound.** Upload any drawing or photo and read it as a spectrogram, using the same synthesis as Part 1. Choose which pitches the top and bottom of the image stand for. Images exported from Part 1 come back unchanged, which closes the recording → picture → sound cycle.
- **Part 3 · Image as music.** Read the image as a musical score instead: columns are steps in a rhythm grid, rows are notes of a key and scale, played by simple instruments with reverb. Compare the score (top) with the spectrogram of the sound it became (bottom) to see what each representation keeps and drops.

**Demo walkthrough**
1. *Part 1, hear what phase does.* Press **Example recording**, then **Play**: it sounds like the original (mismatch about −48 dB, with a "Full cycle" note). Press the **Random** phase button, which plays the same picture with random phase: rough sound, much higher mismatch (about −4 dB). That difference is what the spectrogram hid. The phase buttons play immediately, so you can switch between them to compare. Try **Griffin-Lim** with Iterations at 1, then 100. Use **Play original recording** to compare by ear.
2. *Part 1, draw.* Press **Example drawing**, or paint with the **Harmonics** brush, and play. Compare the top picture (what you drew) with the bottom (what the sound actually contains).
3. *Part 2.* Press **Example image**, then Play. Switch **Musical (log)** to **Linear frequency** and play again. Optional round trip: **Save picture (PNG)** in Part 1, then upload it in Part 2 with the **Spectrogram picture** preset.
4. *Part 3.* Press **Example score image**, then Play (it loops). Change the Instrument, Key and Scale, and Note threshold, and play again. Notice the top picture is a score of discrete notes and the bottom is the spectrogram of the sound they became.

The decibel figures are from my own tests and will differ slightly on your machine, especially for random phase and Griffin-Lim.

## Run it

Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). No installation, no server, no internet connection needed. It is one self-contained file, so it can also be hosted as a web link (for example with GitHub Pages) by uploading it.

## How to use it

1. **Draw** on the top picture. Left to right is time (about 3.5 s), bottom to top is frequency (0 to 11 kHz), and brighter means louder. Brushes: *Soft line* (a pure tone or slide), *Harmonics* (a pitch plus its overtones, like a note on an instrument), *Noise*, *Eraser*.
2. Choose how the missing **phase** is filled in, then press **Play** (or the space bar):
   - **Random phase**: rough and smeared.
   - **Aligned phase**: a buzz at the frame rate.
   - **Griffin-Lim**: an iterative method that finds a phase making the picture closer to a real sound. Change the number of iterations (try 1, 10, 100).
   - **Original phase**: available after loading a recording; edits to its picture sound natural.
3. Look at the **bottom picture**: the spectrogram of the sound you actually heard. The **mismatch** number (in dB) says how far it is from your drawing.

Other buttons: *Example drawing*, *Example recording* (synthesized in code, with its original phase), *Load audio file* (first 3.5 s, mono), *Save WAV*.

Things to try: load the example recording, erase the middle note, and compare Original phase against Random phase. Draw a horizontal line and a vertical line and see which one a real sound can have. A sharp vertical line is a click, and its phase matters a lot.

## Part 2: image to sound

Switch to the **Part 2** tab, upload a drawing, photo or spectrogram picture (or press *Example image*), and press Play. The image is stretched over the 3.5 s canvas: each pixel column is one time slice, each row a frequency, brightness is loudness.

- **Mapping presets:** *Drawing or photo* uses musical (log) pitch spacing between the "bottom" and "top" frequencies you choose, and switches on **Dark = loud** automatically for light paper. *Spectrogram picture* is the exact linear, full-range reading, for images exported by this app.
- **Silence below** removes a noisy background; **Contrast** makes only the brightest parts loud (above 1) or boosts midtones (below 1).
- All phase methods from Part 1 work here, so you can hear the same picture under random phase, aligned phase and Griffin-Lim.

## Making it sound like music

A picture put straight through a spectrogram usually sounds like noise, because it has energy at many unrelated frequencies. Two additions give it musical structure:

- **Tonal clean-up** (Parts 1 and 2, under *Tonal*): keeps only the strongest N spectral peaks in each time slice and rebuilds them as clean tones. **Snap to scale** moves each peak to the nearest note of the chosen *Key* and *Scale* (major, natural minor, major or minor pentatonic, blues, dorian). The resolution of the analysis is about 21 Hz, so snapping is only accurate above roughly 200 Hz.
- **Part 3, Image as music:** skips the spectrogram. The image is divided into a grid: columns are steps (16 to 48, shown with the implied tempo), rows are notes of the chosen key and scale over 2 to 4 octaves. A cell becomes a note if its brightest pixel passes the **note threshold**; **notes at once** keeps only the brightest cells in each step. Instruments (pluck, bell, organ, pad) are additive synthesis (sine partials with an envelope), followed by a small reverb. The result loops seamlessly. The top picture is the score; the bottom picture is the spectrogram of the resulting sound, so you can compare the two representations. *Hold long notes* joins neighbouring bright cells into one sustained note (organ and pad). Tip: thick white shapes on black work best, and **Dark = loud** is switched on automatically for light backgrounds.

## The full cycle (recording to picture to sound)

1. In Part 1 press *Example recording* (or load your own audio). Play it with **Original phase**: it matches the recording almost exactly (mismatch about -48 dB), which confirms the STFT and overlap-add are correct. *Play original recording* lets you compare by ear.
2. Change only the phase mode to **Random phase** and **Griffin-Lim**. The picture is the same, so the difference is what dropping phase costs.
3. Press *Save picture (PNG)*, then in Part 2 choose the *Spectrogram picture* preset and upload that PNG. It reads back pixel-for-pixel (tested), so you can compare a recording to its image-and-back version.

## What it does, in plain language

A sound is a wave. Cut it into short overlapping slices and take a Fourier transform of each (the short-time Fourier transform, STFT), and each slice gives a strength and a **phase** for every frequency. A spectrogram keeps only the strengths. Phase is how the waves line up in time. It is hidden in the picture, but the sound needs it.

When you press Play the app has to invent phase, then stitch the slices back together (inverse STFT with overlap-add). Different invented phases give different sounds from the same picture. Most drawings are not the spectrogram of any real sound, so the app can only make the closest real sound. Re-analysing that sound and comparing it to your drawing shows what the representation hid.

## How it works (technical)

- STFT: 1024-sample Hann window, hop 256, 22,050 Hz sample rate, 300 frames, 513 frequency bins. The FFT is a plain radix-2 implementation in `index.html`.
- Brightness maps to magnitude over a 60 dB range.
- Griffin-Lim: repeat (inverse STFT, then STFT, then replace the magnitudes with the drawn ones and keep the new phase). The optional momentum term is the "fast Griffin-Lim" variant (alpha 0.99).
- Mismatch = 10 log10( ||re-analysed magnitude - drawn magnitude||^2 / ||drawn magnitude||^2 ).
- Part 2 mapping: the image is resampled to 300 x 513 and converted to grey; for each frequency bin the matching image row is found (log or linear scale between the chosen bottom and top frequencies), optionally inverted, thresholded and contrast-adjusted into the brightness 0 to 1, then used exactly like a drawing.
- Tonal clean-up: per time slice, local maxima are found, the strongest K kept, each refined by parabolic interpolation, optionally snapped to the nearest scale note, and redrawn as a Hann-shaped main lobe.
- Part 3: the image is reduced to a steps x notes grid (maximum brightness per cell), notes are rendered by additive synthesis (notes wrap around the loop end, and the reverb is run over two passes so its tail wraps too).
- Verified: a saved spectrogram PNG re-uploaded in Part 2 returns identical pixels; STFT then inverse STFT reproduces a signal to about 1e-7; Griffin-Lim lowers the mismatch from about -4 dB to about -17 dB (-26 dB with momentum) in 60 iterations on a test signal.

## Credits and sources

- Code written with support from **Claude**. No external libraries, datasets or audio files are used.
- D. W. Griffin and J. S. Lim, "Signal estimation from modified short-time Fourier transform," *IEEE Transactions on Acoustics, Speech, and Signal Processing*, 1984.
- N. Perraudin, P. Balazs and P. L. Søndergaard, "A fast Griffin-Lim algorithm," *IEEE WASPAA*, 2013.
- M. R. Schroeder, "Natural sounding artificial reverberation," *J. Audio Eng. Soc.*, 1962 (the reverb structure).
- Browser Web Audio API for playback and decoding uploaded audio; the browser canvas API for reading uploaded images. The colour map is hand-tuned to resemble matplotlib's "inferno".
