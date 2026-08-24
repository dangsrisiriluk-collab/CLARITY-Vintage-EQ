# CLARITY Vintage EQ — Installers

## macOS
1. Build VST3 with `scripts/build-macos.sh`.
2. Run `scripts/package-macos.sh "path/to/Clarity Vintage EQ.vst3"`.
3. Install the generated `CLARITY_Vintage_EQ_macOS_Installer.pkg`.
4. For release distribution, set `APPLE_CODESIGN_IDENTITY` and optionally `APPLE_INSTALLER_IDENTITY`, then notarize the signed package with Apple.

## Windows
1. Build VST3 with `scripts/build-windows.ps1`.
2. Run `scripts/package-windows.ps1 -Vst3Path "path\\to\\Clarity Vintage EQ.vst3"`.
3. If Inno Setup is installed, the script creates `CLARITY_Vintage_EQ_Windows_Installer.exe`; otherwise it creates a portable ZIP.

## AAX
AAX is separate because the Avid AAX SDK is not distributable with this project. Build with an authorized SDK, then sign/validate according to Avid's requirements.
