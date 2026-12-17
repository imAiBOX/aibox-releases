# AiBOX Downloads

Public download mirror for **AiBOX** installers. Only binary installers are hosted here; the application source code is private.

**Latest release: v0.1.73** · [All releases](https://github.com/imAiBOX/aibox-releases/releases) · [Official website](https://aibox.im/) · [Download page](https://aibox.im/download/)

## Download v0.1.73

| Platform | Installer | Size | SHA-256 |
|---|---|---:|---|
| macOS (Universal, macOS 12+) | [AiBOX-v0.1.73-macos-universal.dmg](https://github.com/imAiBOX/aibox-releases/releases/download/v0.1.73/AiBOX-v0.1.73-macos-universal.dmg) | 17,595,221 bytes | `344512a151871859745016ad9db7682a0bbff7581b20d1100eda7b359035a04e` |
| Windows (x64) | [AiBOX-v0.1.73-windows-x64.exe](https://github.com/imAiBOX/aibox-releases/releases/download/v0.1.73/AiBOX-v0.1.73-windows-x64.exe) | 22,572,544 bytes | `0fa1dea2f94e5db7e8648882c56906a050e9d5abb27042c49e4a7d1673e28afd` |

Previous release: [v0.1.72](https://github.com/imAiBOX/aibox-releases/releases/tag/v0.1.72)

## Verify your download

Every installer must match the SHA-256 checksum above. Compare it before running the file; if it differs, delete the file and download it again from another source.

```bash
# macOS
shasum -a 256 AiBOX-v0.1.73-macos-universal.dmg

# Windows (PowerShell)
Get-FileHash .\AiBOX-v0.1.73-windows-x64.exe -Algorithm SHA256
```

The machine-readable version manifest, including checksums and mirror URLs, is available at <https://aibox.im/api/release>. AiBOX itself verifies the SHA-256 of every download and falls back to another mirror if a source fails or returns an unexpected file.

## Notes

- Downloading is free. Using AiBOX on a device requires an activation code.
- This repository is an official mirror; the primary download page is <https://aibox.im/download/>.
- AiBOX is not affiliated with the third-party applications listed in its catalog. Their names and trademarks belong to their respective owners.
