<h1 align="center">Antares Harmony Engine Evo - Vocal Harmony Plugin for Windows 10/11</h1>

<p align="center"><i>Antares Harmony Engine Evo is a vocal harmony generation plugin from Antares Audio Technologies. It builds up to four harmony voices from a single lead vocal and lets you play those harmonies in real time from a MIDI keyboard. It is used by producers, engineers, and singers who want arranged backing vocals inside a DAW session.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Antares Harmony Engine Evo on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://fluxwarm.github.io/antares-harmony-engine-evo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Antares Harmony Engine Evo

Antares Harmony Engine Evo is a VST3 vocal harmony generator made by Antares Audio Technologies, the company behind Auto-Tune. Unlike simple pitch shifters or chorus effects, it creates independent harmony voices that follow a chord you set, and unlike a full vocal doubling suite it stays focused on one job: turning a single vocal take into a stacked harmony arrangement. Each of the four harmony voices has its own level, pan, pitch, vibrato, and humanization controls, so the stack sounds like separate singers rather than one voice copied four times.

The plugin was built for studio vocal production, where a lead track usually sits in a DAW project next to compressors, EQs, and reverb. On Windows it installs as a plugin into your VST3 folder and loads on a vocal insert, so your existing session routing, automation, and mixdown workflow stay intact. It can either read harmony intervals from its own chord controls or receive chords live from a MIDI track routed to it.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB |
| Host | VST3-compatible DAW, 64-bit | VST3-compatible DAW with MIDI routing to plugins |
| Storage | 500 MB free space | 1 GB free space on an SSD |
| Audio | Any ASIO or WASAPI interface | Low-latency ASIO interface for live MIDI triggering |

## What It Does

* Generates up to four independent harmony voices from a single monophonic lead vocal.
* Shifts each harmony voice to the intervals of a chord you define with the chord and key controls.
* Follows chords sent over MIDI so you can play harmony changes live from a keyboard track.
* Applies per-voice vibrato depth and rate to give each harmony its own character.
* Humanizes timing, pitch, and vibrato per voice so the stack drifts like a real vocal group.
* Sets the level and stereo pan of each harmony voice independently of the others.
* Syncs to your DAW's tempo so timing-related settings follow the session grid.

## Why It's Useful

Recording real backing vocals takes time, setup, and at least one more person in the room. Harmony Engine Evo lets a single singer lay down a lead and hear a full four-part stack before anyone else is booked. That is useful when you are demoing arrangements or writing parts, because you can audition chord changes in seconds instead of re-recording passes.

Some sessions do not have a harmony singer available at all, and some parts are too dense to double by hand without burning a whole day. With the plugin you can place a harmony arrangement on an insert and adjust it bar by bar. When the arrangement changes, you edit the MIDI or the chord settings instead of stacking new takes.

The humanization controls address the thing that usually gives fake harmonies away: everything moving at exactly the same time. Small timing and pitch offsets across the four voices make the stack sit like several people singing the same part. For demos, scratch vocals, and even final mixes that need a wide backing sound, that is often enough to avoid bringing in extra vocalists.

## Getting Started

1. Download the Antares Harmony Engine Evo installer from the download button above and run the EXE.
2. When the installer asks for a plugin folder, point it at the VST3 location your DAW scans, then let the install finish.
3. Open your DAW, rescan plugins, and add Harmony Engine Evo to an insert on a mono lead vocal track.
4. Set the Key and Chord controls to match the section of the song, and raise the levels of the harmony voices you want to hear.
5. Play the vocal and confirm the harmony voices track the lead pitch without artifacts, then save the project.

## Common Tasks

**Build a four-part stack from one vocal.** Insert Harmony Engine Evo on the lead track, set the key, choose a chord, and bring up the four voice levels. Each voice can be panned and panned apart to widen the stack.

**Trigger harmonies from a MIDI track.** Route a MIDI track in your DAW to the plugin's MIDI input and enable MIDI mode. Play or draw chords on that track and the harmony voices follow them as the song plays.

**Tame a harmony that sounds too robotic.** Lower the harmony voice's vibrato rate and raise the humanize amount, then nudge its fine pitch slightly off center. Repeat across the four voices so each one sits a little differently.

**Match a harmony to a specific interval.** Set the chord controls to the target chord and adjust the individual voice pitch offsets. This lets you place one voice on a fifth or an octave without changing the rest of the stack.

## FAQ

### Does Harmony Engine Evo work with any DAW on Windows?
It loads as a 64-bit VST3 plugin, so any Windows DAW that hosts VST3 instruments and effects can run it. Check that your DAW scans the folder where the installer placed the plugin.

### Can I play the harmony voices live from a MIDI keyboard?
Yes. Route MIDI from your keyboard or a MIDI track into the plugin and enable MIDI harmony triggering. The harmony voices will follow the chords you play while the lead vocal plays.

### Does it need a separate license manager?
Antares products are authorized through the Antares account you create during install. Log in with that account when the plugin first opens so the license can activate.

### Can I use it on more than one harmony part in the same song?
You can load as many instances as your CPU allows, one per lead or backing track. Many producers use one instance per vocal section to keep arrangements separate and easy to automate.

## Notes

Antares Harmony Engine Evo is a product of Antares Audio Technologies. Windows is a trademark of Microsoft Corporation. VST3 is a trademark of Steinberg Media Technologies. All other product names belong to their respective owners.