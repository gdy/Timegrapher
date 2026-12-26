# Watch Timegrapher

A single-file web app that measures mechanical watch accuracy using your phone's microphone or uploaded audio recordings. Reports rate in seconds/day (s/d) with an uncertainty, beat error, and amplitude.

**[Open the app](https://gdy.github.io/Timegrapher)**

## How to use

### Live microphone
1. Open in Safari (iOS) or any desktop browser
2. Pick your watch from the list to fill in its beat rate and lift angle, or leave the beat rate on **Auto-detect** and set the lift angle yourself. Optionally note the position (dial up, crown down…)
3. Wind the watch fully. The easiest setup: wear it face up and stand the phone on its bottom edge so the microphone rests on the crystal (the app shows a diagram). On an iPhone the mic is the small hole on the bottom edge, beside the charging port. Pressing the caseback against the mic also works
4. Tap **Measure 30 s**: it records for 30 seconds, stops by itself and adds the result to the results log, tagged with the watch and position, so you can measure each position in turn and compare. Or tap **Start microphone** to keep listening until you stop it. Results appear after 5 seconds and keep refining over the most recent 30 seconds

The level bar is in decibels and the waveform zooms itself to the signal (the `zoom ×N` label shows by how much), so a faint watch is still visible. If no audio reaches the app at all, it says so instead of waiting.

### Audio file upload
1. Record 15–30 seconds of your watch ticking (voice memo, etc.)
2. Tap **Upload audio** and select one or more files
3. Results appear with rate, beat error, and amplitude

## Features

- Rate with a quoted uncertainty (typically ±0.2–0.4 s/d from a 15–30 s phone recording)
- Beat error and amplitude measured from the averaged tick/tock pattern
- Timing trace like a bench timegrapher: one dot per beat, tick and tock as two lines
- Watch presets for common Rolex, Tudor, Omega, Vacheron Constantin, Audemars Piguet, Patek Philippe, Cartier, JLC, Zenith, Breitling, IWC, Longines, Seiko, King Seiko and Grand Seiko models and Swiss/Japanese movements. Each fills in the beat rate and lift angle and says where the lift angle comes from; when no lift angle is published, it says amplitude is approximate
- Auto-detects the beat rate by folding at all six standard rates and keeping the one with the clearest tick/tock pattern. If nothing fits, it says so and dims the rate instead of presenting it as fact
- Warns when the beat pattern doesn't fit a beat rate you picked by hand, and names the rate it does fit
- Quartz watches that tick once a second: checks they are stepping evenly, then gets the rate from two readings 4 to 12 hours apart (see below)
- Notes the watch and position with each result. Measure a watch from the list in two or more positions and the log shows its average rate and the spread between positions
- Remembers your settings in this browser
- Finds the ticks whatever pitch they sit at: some recordings only carry them at 6–12 kHz, buried under low rumble
- Ignores bumps, handling noise and stretches with no watch on the mic
- Starts the measurement over if a call or another app interrupts the audio, since the length of the gap can't be known
- Multi-file upload for comparing watches, with a copy-paste friendly results log. The last 50 results stay in your browser between visits until you clear them
- Works on iOS Safari, Chrome, Firefox, and desktop browsers
- No server, no dependencies — everything runs client-side in a single HTML file
- Audio never leaves the device. The only thing sent anywhere is one anonymous visit count on gdy.github.io: a single image request to [GoatCounter](https://www.goatcounter.com/) with the page as `/Timegrapher/`, the title, and the referring site's origin. There's no script and no cookie, and visitors with Global Privacy Control or Do Not Track set aren't counted. Local copies and forks send nothing; to count your own deployment, set `GOATCOUNTER_CODE` and `VISIT_COUNTER_HOST` in `index.html`

## Supported beat rates

- 18,000 BPH (2.5 Hz)
- 19,800 BPH (2.75 Hz) — the JLC 920 family: 1970s VC 222, AP Royal Oak "Jumbo", Patek Nautilus 3700
- 21,600 BPH (3 Hz)
- 25,200 BPH (3.5 Hz)
- 28,800 BPH (4 Hz) — the most common today
- 36,000 BPH (5 Hz)

## Quartz watches

Works with quartz watches whose second hand steps once a second. Sweeping, digital and solar-paused watches make no usable tick.

1. Pick **Quartz watch** from the list and tap **Measure 30 s**
2. Do the same 4 to 12 hours later, without setting the watch in between
3. The log then shows its rate; further readings a day or more apart keep tightening it

A single reading only confirms the ticking is even. It can't judge the rate: a good quartz watch is within about half a second a day, less than the error of a phone's audio clock. So each reading notes where in the second the ticks fall by the phone's network-set time, and the rate is how far that has moved. The quoted ± assumes the two readings are good to 0.15 s together, about ±0.3 s/d after 12 hours and ±0.02 after a week. Ticks can't show whole seconds, so if the watch is out by one or more, check it against a clock instead. If the watch has been set, or the gap is too long to count the seconds, tracking starts again.

## Tips for accurate readings

- Wind the watch fully first: a hand-wound watch until the crown stops, an automatic about 40 turns of the crown. The mainspring's force falls as it runs down, and amplitude and rate fall with it, so readings are only comparable from the same state of wind. Comparing fully wound with 24 hours later shows how much the watch changes over a day
- Rest the microphone directly on the watch, on the crystal or the caseback: contact gives the best signal
- Keep the watch still: position changes shift the rate, and the reading averages over them
- Longer recordings give a tighter rate; amplitude needs a reasonably strong signal and shows `--` when the faint first sound of each beat can't be picked out
- Amplitude depends on the lift angle setting. Most movements are 50–52°, but some differ by enough to matter, so look up your calibre
- Beat error is the standard timegrapher figure: half the difference between the tick-to-tock and tock-to-tick intervals. When the first sound of each beat (the unlock) is clear, it is timed from the unlock, as tg and bench timegraphers do; otherwise from the whole beat pattern. It is marked *uncertain* (dimmed live) when the two halves of the recording disagree by more than 0.25 ms
- The quoted ± covers the measurement only. The phone's own audio clock is typically good to a few seconds per day, which no recording length can improve

## Checked against reference recordings

The engine was checked against the [timegrapher corpus](https://github.com/peterhudson/timegrapher-corpus) (CC0): bench-pickup recordings of real movements, each also read by [tg](https://github.com/vacaboja/tg). On a minute of each take, the beat rate was auto-detected correctly on all nine watches (28,800, 25,200 and 21,600 bph, including two co-axials and one recorded with voices in the room). Against tg's 10-minute readings, rate agreed within about 0.4 s/d on the watches that ran steadily (two drifted during their takes), beat error within about 0.15 ms, and amplitude within about 11° (6° on average over the five lever movements, from 30 seconds of each). The empty-stand recording gives no reading.

## Tech

Single HTML file using the Web Audio API. A phone recording is too noisy to time ticks one by one, so the sound's energy envelope is folded at the watch's period: hundreds of beats stack into one clean average beat pattern. The audio is first split into seven bands from 0.8 to 16 kHz, each scaled by its own noise level; bands are then weighted by how clearly they show the beat (a matched filter), so the ticks are found wherever they are loudest relative to the background, and bands with only noise drop out. A search over some 800 trial periods finds the fold that is sharpest (short blocks are folded once per group of similar periods and then added up shifted, so each trial costs a fraction of a full fold); tracking that pattern's phase through the recording (each stretch compared against the pattern built from everything else, so it can't match itself) and fitting a robust line gives the rate and its uncertainty. The averaged pattern shows the escapement's separate sounds, so beat error comes from the offset between the tick and tock patterns, and amplitude from the time between the first sound (unlocking) and the last (drop) together with the lift angle.

Microphone audio is captured with an AudioWorklet on the audio thread. The older ScriptProcessorNode drops a 128-sample block whenever the page is briefly busy, and each drop shifts every later tick by 2.7 ms; in testing that turned a +9 s/d watch into a +100 s/d reading. Each captured chunk carries its frame number, and any gap is filled with silence so later ticks keep their true times.

The analysis runs in a background worker built from the page's own code, so the live display stays smooth on a phone; if a browser won't start the worker, it runs on the page instead.
