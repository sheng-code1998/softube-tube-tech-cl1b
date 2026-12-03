<h1 align="center">Softube Tube Tech Cl1b - Optical Tube Compressor Plugin for Windows 10/11</h1>

<p align="center"><i>A software recreation of the classic Tube Tech CL 1B optical compressor, sold by Softube as a plugin for Windows DAWs. It is used by vocal producers, mixing engineers and mastering rooms that want the smooth, glue-like compression of the original hardware without owning it.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6f42c1?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Softube Tube Tech Cl1b on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sheng-code1998.github.io/softube-tube-tech-cl1b/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Softube Tube Tech Cl1b

Softube Tube Tech Cl1b is an audio plugin that emulates the Tube Tech CL 1B, a hybrid optical tube compressor from Denmark that has been a vocal-tracking staple since the 1990s. Softube builds it as a native Windows plugin rather than a sample pack or a generic stock compressor, and it models the original's opto gain cell, tube stage and transformer behavior instead of approximating them with a digital envelope follower.

It was made for people working inside a DAW on Windows, whether that is a tracking session where a vocalist needs gentle level control on the way in or a mix session where a bus needs the CL 1B's particular thickening. The plugin loads as a VST, VST3 or AAX insert in the host application, so it sits alongside your other channel strips and reverbs the same way any other plugin does. Presets travel with the project, and the same license also runs on macOS if you later move a session between machines.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel or AMD dual-core 2 GHz | Intel or AMD quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any display adapter | Any display adapter, 1280x800 or higher |
| Storage | 250 MB free for plugin and presets | 500 MB free on an SSD |
| Host | A VST2, VST3 or AAX 64-bit compatible DAW | A recent 64-bit DAW with sidechain support |

## What It Does

* Compresses audio through an optical gain-reduction stage that reacts with the slow, program-dependent feel of the hardware.
* Applies the CL 1B's tube and transformer coloration, adding weight and a soft top end rather than a clean brickwall.
* Lets you set attack and release so the compressor can be fast enough for vocals or slow enough for a full mix bus.
* Filters the sidechain with a high-pass control so low-frequency energy does not trigger excessive gain reduction.
* Blends the compressed signal with the dry signal through a parallel mix knob for parallel compression inside one insert.
* Stores and recalls presets that match the project, so a vocal chain can be reopened on another machine.
* Runs as VST, VST3 or AAX in a 64-bit Windows host, with parameter automation available from the DAW.

## Why It's Useful

Vocals are the most common reason people reach for this plugin. A singer who moves between a whisper and a belt will overload a clean digital chain, and a fast modern compressor will flatten the dynamics until the performance sounds stiff. The CL 1B's opto behavior grabs the loud parts and lets go slowly, so the level stays in check while the phrasing still breathes.

On a mix bus or a drum bus, the same character does something different. Instead of clamping transients, it pulls the whole group together and adds a little tube thickness, which is often what a mix needs when individual tracks sound fine but the sum feels thin. The sidechain filter helps here too, keeping kick and bass from pushing the compressor around and making the bus pump.

The parallel mix control matters for anyone who has tried to set up a duplicate track and a send just to run parallel compression. Here the blend happens inside the plugin, so you can dial in the amount of compressed signal against the dry one and hear the result immediately, without extra routing or latency compensation to think about.

## Getting Started

1. Run the Softube installer for Windows and let it place the VST3, VST2 and AAX files in their default folders.
2. Open your DAW and rescan plugins, or restart it so the new plugin appears in the insert list.
3. Insert Softube Tube Tech Cl1b on a vocal track and set the input gain so the meter shows gain reduction on the loudest phrases.
4. Set attack around the middle of its range and release toward the slower side, then adjust the sidechain filter to about 100 Hz for a vocal.
5. Pull the mix knob slightly back from full wet and confirm the track still sounds natural before committing.

## Common Tasks

**Track a vocal with gentle compression.** Insert the plugin on the vocal channel, lower the threshold until the meter shows 3 to 5 dB of reduction on peaks, and set release slower so the level settles between phrases. Print the take with the plugin active if you want the compression baked in.

**Glue a drum bus.** Place the plugin on the drum bus, set a slower attack so transients pass through, and raise the sidechain filter to tame kick and bass triggering. A small amount of mix knob backed off from full wet keeps the original punch.

**Set up parallel compression on a mix.** Insert the plugin on the mix bus, push the threshold hard for heavy reduction, then lower the mix knob until the compressed layer sits under the dry mix. Adjust attack and release to taste while the full mix plays.

**Match a reference vocal chain.** Open the preset browser, load a CL 1B preset from the factory bank, and adjust input gain and output level to match your track. Save the result as a user preset so the same setting can be recalled on the next song.

## FAQ

### Does the plugin need an iLok USB dongle to run?
No. Softube authorizes the CL 1B through the Softube account and the Softube Central application, so the license lives on the machine rather than on a physical key.

### Can I use the sidechain filter without an external key input?
Yes. The sidechain filter works on the plugin's own internal detector, so it shapes what the compressor reacts to even when nothing is routed into the sidechain input.

### Does it run natively on Apple Silicon Macs?
It does, and the same license covers both platforms. On Windows it installs as a 64-bit VST, VST3 and AAX plugin.

### Can the mix knob be automated from the DAW?
Yes. Every control, including the mix knob, attack, release and sidechain filter, is exposed as an automatable parameter in hosts that support plugin automation.

## Notes

Softube and Tube Tech are trademarks of their respective owners. Tube Tech CL 1B is a product of Tube Tech, and Softube Tube Tech Cl1b is an officially licensed emulation. Windows is a trademark of Microsoft Corporation.