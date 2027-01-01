---
title: Elysium synth plugin
slug: elysium
draft: false
description: An additive synthesiser for creating chordal drone-based textured soundscapes.
categories:
  - music
tags:
  - tools
  - performance
year: 2026
location: Outer Space
featured: false
featuredImage: /images/uploads/Screenshot 2026-02-11 at 11.01.51.png
plugin:
  name: Elysium
  type: Drone synth for plugdata
  image: /images/uploads/plugin-elysium.jpg
videoUrl: https://youtu.be/gBaBZgYGAqQ
technologies:
  - Plugdata
  - DSP
  - Audio Synthesis
  - VST plugin
links:
  paper: ''
  video: ''
  github: ''
publishedDate: 2026-03-03T01:00:00
relatedProjects:
  - customer-education-framework
---

# Elysium

Elysium is a synthesiser where you can build and evolve textured harmonic layers of drone-based bliss from scratch.

:::buttons

Download Elysium free | https://payhip.com/b/SrKhN
:::

Using additive synthesis, construct chords of sine waves, control movement, add layers, apply distortion and reverb, sit back and bliss-out.

## Technical Implementation

Elysium is built using the free/open source [plugdata](https://plugdata.org/) environment for the Pure Data visual programming language. This started life in a different guise years ago as an iPhone app, but I recently rewrote it for the modern world as a plugin directly for the DAW.

I refactored my old patches from the (now defunct) pd-extended library, to run in pd-vanilla. This was to allow me to compile it in Heavy for C++/native VST development but I quite liked working through plugdata in a DAW.

The synth consists of 3 banks of oscillators. Sine waves, harmonic notes, and organ notes (both the Harmonic and Organ notes are additive sine functions). Each bank has two sets of 8 notes of identical pitches. You adjust the volume levels of the pitches to build chords that cross-fade from one to the other. And you set the base pitch of note 1, the the octave, and the scale which determines the relative pitches across the bank.

Each of the three banks has a set of  effects including chorus, distortion, and AM/FM modulation, and they all  pass through a global reverb unit I built, _Space,_ where you control characteristics as opposed to just straight up reverb params. The modulation processor is based on an old analogue Throbbing Gristle device, but it's my own interpretation of it (I reused it in Orbit).

## Download Elysium

Free for macOS, Windows and Linux. Runs in [plugdata](https://plugdata.org/), which is also free, so install that first.

:::buttons

Download Elysium free | https://payhip.com/b/SrKhN
:::

Leave the price at 0, enter your email, and Payhip will send you the download link. You can pay something if you'd like to, but you don't have to.

Use plugdata on its own, or as a plugin in your DAW. Elysium is an editable .pd patch, so you can open it up and change it.
