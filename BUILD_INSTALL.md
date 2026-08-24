# CLARITY Vintage EQ — Build & Install

## Windows 10/11
Install Visual Studio 2022 with Desktop C++ and CMake. Download JUCE 7.x, then:

`powershell -ExecutionPolicy Bypass -File scripts/build-windows.ps1 -JUCE_DIR C:\JUCE`

Copy `Clarity Vintage EQ.vst3` to:
`C:\Program Files\Common Files\VST3\`

## macOS Intel / Apple Silicon
Install Xcode Command Line Tools and CMake. Download JUCE 7.x, then:

`./scripts/build-macos.sh /path/to/JUCE`

Copy `Clarity Vintage EQ.vst3` to:
`/Library/Audio/Plug-Ins/VST3/`

For distribution, the binary should be codesigned and notarized with an Apple Developer account.

## AAX / Pro Tools
AAX requires the Avid AAX SDK. The SDK is intentionally not bundled. After obtaining it from Avid, configure `-DAAX_SDK_PATH=/path/to/AAX_SDK`. Production distribution may require Avid validation/signing and Apple code signing/notarization on macOS.

## GitHub Actions
Push this project to GitHub and run **Actions → Build CLARITY Vintage EQ**. It builds Windows and macOS VST3 artifacts automatically. This is the recommended way to produce platform binaries without sharing SDKs in the project.
