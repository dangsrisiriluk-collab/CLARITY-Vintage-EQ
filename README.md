# CLARITY Vintage EQ v2.1

A premium 5-band parametric equalizer concept built with JUCE. The DSP is functional: five independent EQ bands, HPF/LPF, input/output trim, optional automatic makeup compensation, and a vintage saturation stage.

## Features
- 5 independent bands: Low Shelf / Peak / High Shelf / Notch
- Frequency: 20 Hz – 20 kHz
- Gain: -18 dB – +18 dB
- Q: 0.10 – 10.0
- Interactive EQ graph: drag band nodes to change frequency and gain
- HPF / LPF
- Input / Output trim
- Vintage character control
- Auto Gain compensation
- Bypass and A/B state swap
- Factory presets for vocals, guitars, bass, drums, keys, strings, brass, percussion and mix/master
- Save/load `.claritypreset` files
- VST3 target
- Optional AAX target when the Avid AAX SDK is supplied to CMake
- Resizable editor

## Factory preset library
32 presets are included:

**Vocals:** Clear & Present, Warm Radio, Airy, Male Body, Female Shine, Intimate, De-Box

**Guitar:** Acoustic Natural, Acoustic Sparkle, Electric Rhythm, Electric Lead, Clean Jangle

**Bass:** Tight, Vintage, Sub Focus, Pick Clarity

**Drums:** Kick Punch, Kick Deep, Snare Crack, Snare Body, Drum Glue, Cymbal Air

**Keys:** Piano Warm, Piano Bright, Synth Clean, Synth Vintage

**Other:** Strings Smooth, Brass Presence, Percussion Natural, Mix Gentle Vintage, Mix Modern Air, Master Open & Tight

## Build requirements
- JUCE 7.x or newer compatible with your compiler
- CMake 3.22+
- macOS: Xcode command-line tools / Xcode
- Windows: Visual Studio 2022 with C++ desktop development
- AAX: Avid AAX SDK and the appropriate AAX development/signing setup

## VST3 build
From this folder:

```bash
cmake -B build -DJUCE_DIR=/path/to/JUCE
cmake --build build --config Release --target ClarityVintageEQ_VST3
```

The exact output directory depends on platform and JUCE/CMake configuration.

## AAX build
Supply the AAX SDK path:

```bash
cmake -B build-aax -DJUCE_DIR=/path/to/JUCE -DAAX_SDK_PATH=/path/to/AAX_SDK
cmake --build build-aax --config Release --target ClarityVintageEQAAX_AAX
```

AAX plug-ins may require Avid-specific validation, signing, and deployment steps before they can be distributed or loaded in a production Pro Tools environment.

## Notes
This repository is source code, not a pre-signed commercial binary. The project intentionally does not bundle JUCE or the Avid AAX SDK.

## Platform packaging
This package now includes `BUILD_INSTALL.md`, Windows/macOS build scripts, and a GitHub Actions workflow that produces VST3 artifacts for both platforms. The resulting binaries are platform-specific and cannot be one universal VST3 file.
