# Build CLARITY Vintage EQ installers automatically

1. Create a GitHub repository.
2. Upload this entire project.
3. Go to **Actions** → **CLARITY Vintage EQ - Build Installers**.
4. Click **Run workflow**.
5. Wait for Windows and macOS jobs to finish.
6. Open the workflow run and download the artifacts:
   - `CLARITY-Windows-x64`
   - `CLARITY-macOS-arm64`
   - `CLARITY-macOS-x86_64`

The Windows artifact contains the VST3 and, when Inno Setup is available, an `.exe` installer.
The macOS artifacts contain the VST3 and `.pkg` installer.

For production distribution, add Apple Developer signing/notarization secrets and a Windows Authenticode certificate. AAX requires the Avid AAX SDK and appropriate signing.
