# Alexandria releases

Public release artifacts for [Alexandria](https://github.com/ser356/alexandria) (source is private).

## Install

**macOS** (Apple Silicon):

```bash
brew tap ser356/cask
brew install --cask alexandria
```

**Windows** (x64) — download from the [latest release](https://github.com/ser356/alexandria-releases/releases/latest):

- `Alexandria_<version>_x64-setup.exe` — installer (asks for admin rights; installs to `C:\Program Files\Alexandria`).
- `Alexandria_<version>_x64-portable.zip` — standalone `alexandria.exe`, no install. Needs WebView2 (built into Windows 11 and updated Windows 10).
- `SHA256SUMS-windows.txt` — checksums. Verify before running:

```powershell
Get-FileHash .\Alexandria_<version>_x64-setup.exe -Algorithm SHA256
```

Binaries are not code-signed: SmartScreen will warn on first run
(**More info → Run anyway**).
