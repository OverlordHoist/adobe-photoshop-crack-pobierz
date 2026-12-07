# Photoshop 2026 (27.1) — offline installer

| | |
|---|---|
| Build | 27.1, full desktop |
| System | Windows 10 22H2 / 11, x64 |
| Activation | local patch, no Adobe ID |
| Extras | Camera Raw, neural filters, brush and gradient sets |

<p><a href="__RELEASE__"><img src="https://img.shields.io/badge/download-27.1-31a8ff?style=for-the-badge&labelColor=141414" alt="download"></a></p>

`archive password: 5MFt8pKZFf`

## In the archive

- complete offline installer, nothing downloaded during setup
- licence patch, applied over the program folder
- Camera Raw and the neural filter models pre-fetched
- brush, gradient and pattern sets

## Install

1. Extract with the password
2. Network off, or block `Photoshop.exe` in the firewall
3. Run `Photoshop_2026_installer.exe` as administrator
4. Default path, clear the launch box on the last screen
5. Copy `patch` into the install folder, overwrite
6. Start the app, `Help → Manage my account` should show no trial counter

Full order: [docs/INSTALL.md](docs/INSTALL.md)

## Failures

| Symptom | Cause |
|---|---|
| Trial banner | patch copied after the first launch |
| Neural filters greyed | model files not copied, redo step 5 |
| Camera Raw refuses to open | patch went to the wrong folder depth |
| Canvas flickers on scroll | GPU compositing off in preferences |

<details>
<summary>Neural filters stay disabled</summary>

They need the model cache in place before the first start. Close Photoshop, copy the `models` folder
from `patch` into the install directory, reopen.
</details>

## Notes

- 8 GB RAM for anything above 3000 px canvases, 16 GB comfortable
- keep the Adobe updater blocked until the copy step is done
- scratch disk on an SSD, the default system drive fills up fast

## Changelog

**27.1** — installer rebuilt, telemetry stub removed, model cache refreshed. See
[CHANGELOG.md](CHANGELOG.md).
