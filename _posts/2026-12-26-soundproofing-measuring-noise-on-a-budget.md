---
layout: post
title: "Soundproofing: Measuring Noise on a Budget"
date: 2026-12-26
categories: home-diy
tags: building-science
excerpt_separator: <!--more-->
---

To design soundproofing for a house, you need to know how loud the noise sources are and their spectrum. Published noise levels and spectra are available, but measured data is better because the design then fits your specific situation.

I measured two things on a budget, with $115 of gear: the sound level and spectrum of different noise sources, and how much sound the room already blocks as my starting point. It worked well and was easy to do with a calibrated mic, a sound calibrator, an iOS recording app and a Python script.

<!--more-->

## Equipment

| Item | Cost |
|---|---|
| 94 dB sound calibrator | $76 |
| Dayton Audio iMM-6 calibrated mic | $25 |
| Apple USB-C to 3.5 mm headphone jack adapter (has a good ADC) | $9 |
| Mini lapel mic foam covers, 6 pcs (wind filter) | $5 |
| **Total** | **$115** |

I already owned the iPad, stand and USB-C cable.

Software:

- iOS recording app that can turn off the mic automatic gain control (AGC)
- Python script to process the recordings

![Recording gear][recordingGear]

#### Recording App

I built a quick iOS app with the help of Claude AI, using Swift Playgrounds, to make sure AGC is off and the audio is saved as WAV files. It has just the features I needed and worked well for my limited personal use. I did not have to install Xcode or deal with an Apple developer account.

## Measuring Process

For each measurement:

1. Record the 94 dB calibrator
2. Record the noise, 5 minutes outside and 5 minutes inside
3. Record the 94 dB calibrator again

## Mic Placement

- **Outside:** 1 m away from the external wall of the room
- **Inside:** 1 m away from the external wall, adjacent walls and large furniture, at a height of about 1.5 m

The 1 m distance reduces the effect of sound reflections from the walls.

## Measuring Strategy

From best to least ideal:

1. **Two mics:** record outside and inside at the same time.
2. **One mic:** alternate 5 minutes outside and 5 minutes inside. Take multiple sets to average the noise and the room's sound loss.
3. **No access outside the room:** record external noise from inside the room with a large window open.

I used the one mic setup. The less ideal options still give you measured data for your own case.

## Processing the Recordings

Each measurement set gives 4 audio files: calibrator before, noise outside, noise inside, and calibrator after. The Python script takes these along with the mic's calibration file.

What my script does:

1. **Sets the level.** The 94 dB recordings give the offset from digital level to real sound pressure level (SPL).
2. **Checks for drift.** It compares the calibrator recordings from before and after. It warns above 0.3 dB of drift, and leaves the set out of the averages above 1 dB.
3. **Rejects bad recordings.** Noise recordings that are clipped or peak too close to the digital limit are excluded.
4. **Splits the sound into bands.** It uses 27 1/3-octave bands from 25 Hz to 10 kHz and applies the mic's calibration correction to each band.
5. **Calculates the noise reduction.** For steady noise like freeway traffic, it subtracts the inside level from the outside level in each band.
6. **Averages the sets.** Multiple sets are combined into one result.

What it outputs:

- **Summary report:** noise spectrum in dB SPL, overall dBA level, noise reduction by band, a Noise Criteria (NC) rating for the room, and any warnings
- **CSV file:** the same levels by band
- **Plot:** noise spectrum and noise reduction charts

I enter the noise spectrum by hand into my [Soundproof Design Lab]({{ '/pages/soundproof-design-lab.html' | relative_url }}){:target="_blank" rel="noopener"} app.

#### Limitations

- Noise reduction is only calculated for steady noise. For intermittent or impulsive noise, the script reports the levels only.
- The noise reduction is for the room as a whole, including windows and any other sound paths. It is not a rating of the wall alone.
- The script uses one calibration per set, so it handles the one mic strategy. Two mics need a separate calibration for each mic and a modified script.

## Results

These are the results from one set of traffic noise recordings, with the room closed:

- **Outside:** 65.7 dBA average
- **Inside:** 40.5 dBA average, NC-35
- **Noise reduction:** 25.2 dBA
- **Calibrator drift:** 0.15 dB, within the 0.3 dB limit

![Noise spectrum and noise reduction by band][noisePlot]

What the data shows:

- **Weakest bands:** the room blocks the least at 40-50 Hz (15-17 dB) and 315 Hz (18 dB). A single dBA number does not show this.

Next steps:

- **Take more sets.** Traffic was not steady, and with one mic the outside and inside recordings are from different times. One set gives a rough number so need to average out the traffic with multiple sets.
- **Record the noise floor.** I did not, so the reduction above 3 kHz is not reliable. It can be the mic's own noise instead of the room.

Overall:

- The process was easy enough to do and gave me measured levels and spectra to design with.
- This is DIY grade, not pro grade. It is not the most accurate, but it gives me a good idea based on measurements instead of reference materials.

## Conclusion

A calibrated mic, a 94 dB calibrator and a recording app with AGC off are enough to get usable noise data for a soundproofing design. Next, I am looking forward to seeing how this data helps in designing the soundproofing with my [Soundproof Design Lab]({{ '/pages/soundproof-design-lab.html' | relative_url }}){:target="_blank" rel="noopener"} app.

[recordingGear]: <{{ site.baseurl }}/assets/images/recording-gear.jpg>
[noisePlot]: <{{ site.baseurl }}/assets/images/recording-noise-plot.png>
