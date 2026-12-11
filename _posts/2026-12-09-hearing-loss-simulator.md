---
layout: post
title: "Hearing Loss Simulator: Hear What a Hearing-Impaired Person Hears"
date: 2026-12-09
categories: software
tags: health
excerpt_separator: <!--more-->
---

It is hard to understand what someone with hearing loss is dealing with: spoken words can be missed or choppy, too soft or too loud. Hearing aids help, but only so much, and they create new problems like amplifying background noise.

I built a [Hearing Loss Simulator]({{ '/pages/hearing-loss-simulator.html' | relative_url }}){:target="_blank" rel="noopener"} that plays any sound the way a person with a given hearing profile might hear it, with and without a simple hearing aid. It is for audiologists, people with hearing loss, and the family and friends who support them.

<!--more-->

![App screenshots][appScreenshots]

## What the App Does

1. **Simulates hearing loss.** Takes a sound clip and an audiogram profile, and plays it back as the listener might hear it.
2. **Simulates a hearing aid.** Applies a simple hearing aid compensation based on the NAL-R fitting formula on top of the hearing loss profile, to show how much an aid can recover and where it falls short.
3. **Compares side by side.** Switch between the original, hearing loss only, and hearing loss + hearing aid versions of the same clip.
4. **Shows what is affected.** Plots the hearing profile on a "speech banana" audiogram with common daily sounds, so you can see which speech and everyday sounds fall below the hearing threshold.

## Features

- **Hearing profiles:**
  - Age-related hearing loss
  - Noise-induced hearing loss
  - Overall hearing loss at different levels
  - Custom profile, entered from an audiogram done by an audiologist
- **Sounds:**
  - Voice: 10 common phrases used in hearing tests
  - Voice in noise: speech with background babble at 4 levels, from easy to difficult, similar to the QuickSIN test
  - Tone generator: 100 Hz to 10 kHz
  - Your own clip: upload or record
- **Tinnitus:** add a tinnitus effect to the playback.
- **Export:** save a WAV file with the original audio, a 3-second gap, then the same audio with the current playback settings applied (hearing loss only, or hearing loss + hearing aid).

## Limitations

- The app is an approximation built on audio modeling. It illustrates hearing loss; it is not a clinical or diagnostic tool.
- The hearing aid simulation is a single basic fitting formula. Real hearing aids add compression, noise reduction and directional microphones, which are not modeled.
- I built the app with help from AI, so there can be mistakes in the modeling.

## Try It

[Open the Hearing Loss Simulator]({{ '/pages/hearing-loss-simulator.html' | relative_url }}){:target="_blank" rel="noopener"}. Start with a voice clip and the hearing profile of someone you know, then switch between the original and the simulated versions. Hearing the difference makes the challenge much easier to understand than looking at an audiogram chart alone.

[appScreenshots]: <{{ site.baseurl }}/assets/images/hearing-loss-simulator-v1b.png>
