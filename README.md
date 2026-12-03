<h1 align="center">Slate Vmr - Multi-Track Virtual Mixer Rack for Windows 10/11</h1>

<p align="center"><i>Slate Vmr is a virtual mixer rack for Windows that puts a full channel strip, bus routing, and gain staging meters into one workspace. It is built for home studio owners who want album-style mix sessions to stay organized without a physical console.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Slate Vmr on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://arund56.github.io/slate-vmr/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Slate Vmr

Slate Vmr is a multi-track virtual mixer rack from the Slate project, built for Windows 10 and 11. It gives you a virtual channel strip for every track in a session, and it keeps presets, bus routing, metering, and scene snapshots in one place instead of scattered across separate utilities. Where a plain digital audio workstation keeps those controls buried in menus, Slate Vmr surfaces them on a single rack layout that mirrors how a hardware console is actually used.

It was designed for home studio mixing sessions where a producer records, edits, and mixes in the same room, often on one machine. Slate Vmr handles multitrack stems, per-channel strip settings, and routing buses to a stereo master, and it saves these as session files you can reopen on any Windows install. It sits alongside your recording software rather than replacing it, taking the mixing and gain-staging work off the main DAW window so the two can share a machine without fighting for screen space.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 21H2 or newer | Windows 11 version 23H2 or newer |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB |
| GPU | DirectX 11 capable, 1280x720 display | DirectX 12 capable, 1920x1080 display |
| Storage | 1 GB free for install, plus space for session files | SSD with 20 GB free for sessions and snapshots |
| Audio interface | Any WASAPI-compatible output | ASIO-compatible interface with 8 or more outputs |

## What It Does

* Loads multi-track sessions and builds a separate channel strip for every imported track.
* Applies channel strip presets covering gain, EQ, compression, and pan settings to any track.
* Routes tracks to named buses and sends those buses to a stereo master output.
* Meters input and output levels at each stage so gain staging problems are visible before they reach the main mix.
* Saves and recalls scene snapshots that capture fader positions, bus assignments, and strip presets as one recallable state.
* Exports the current mix to a rendered audio file for review or sharing.
* Keeps sessions self-contained so all rack settings travel with the session file.

## Why It's Useful

When you record a band in a single room, the session quickly grows past what one DAW window can show cleanly. Slate Vmr puts every fader and strip in one rack view, so you can compare levels across tracks at a glance instead of clicking through separate windows. That makes it much faster to catch a bass track that is sitting too hot or a vocal that is lost under the guitars.

Gain staging is the part most home sessions get wrong. Slate Vmr shows you input and output levels at each point in the chain, so you can see where a signal is being pushed too hard before it ever hits the master bus. That removes the guesswork of "why does the mix sound thin" and lets you fix the problem at the source.

Scene snapshots are the other feature that earns its keep. If a client asks for a version with a different balance, you store the current state, try the change, and jump back if it does not work. Without that, matching a mix you liked twenty minutes ago means redoing every fader by hand.

## Getting Started

1. Download the Slate Vmr installer from the releases page and run it, accepting the default install location.
2. Launch Slate Vmr and choose your audio interface under Settings > Audio, selecting the ASIO driver if your interface provides one.
3. Open File > Import Session and load a multitrack project folder or a set of individual WAV stems.
4. Set a starting channel strip preset on one track by right-clicking the strip header and choosing from the preset list.
5. Press Play to confirm audio passes through the rack, then watch the meters to check that no channel is clipping.

## Common Tasks

**Build a channel strip from scratch.** Click an empty strip header, choose Init Strip, and adjust gain, EQ, and compression in the inspector. Save the result via the preset menu so it can be reused on later sessions.

**Route tracks to a drum bus.** Select the drum tracks, open the Routing panel, and send them all to a bus named Drums. Then route that bus to the master output and use its fader to control the whole kit with one control.

**Save a mix snapshot for comparison.** With your mix balanced, open Snapshots and click Capture to store the current fader and routing state. Try the alternate mix, then click the snapshot to restore the original settings.

**Export a rough bounce.** Go to File > Export Mix, choose a destination folder and a 24-bit WAV format, and press Render. The export uses the current rack state, so the file matches what you are hearing.

## FAQ

### Can Slate Vmr open sessions from other recording software?

It imports standard multitrack audio files and WAV stems, not proprietary DAW project files. You export the tracks from your recorder as individual audio files, then bring them into Slate Vmr for mixing.

### Does Slate Vmr record audio?

No, it is a mixing environment rather than a tracking tool. You record in your DAW and use Slate Vmr to balance, route, and stage the recorded tracks.

### Where are my scene snapshots stored?

Snapshots are saved inside the session file by default, so they travel with the project. You can also export a snapshot as a separate preset file to reuse its settings on another session.

### Can I run Slate Vmr with a laptop's built-in sound card?

Yes, it works with WASAPI on the built-in output, but latency and channel count are limited. An ASIO-compatible interface is recommended once you move past simple two-track sessions.

## Notes

Slate Vmr is an independent project, and all product names and trademarks mentioned are the property of their respective owners. Session compatibility may differ between versions, so check the release notes before upgrading mid-project.