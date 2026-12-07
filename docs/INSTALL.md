# Install

## Requirements

- Windows 10 22H2 / 11, x64
- administrator rights
- network off, or firewall rule for `Photoshop.exe`
- 20 GB free, SSD preferred

## Steps

1. Extract with the README password
2. Turn the network off, or create the block rule below
3. Run `Photoshop_2026_installer.exe` as administrator
4. Default path, clear the launch checkbox
5. Copy `patch` into the install directory, overwrite all
6. Start Photoshop, `Help → Manage my account`, no trial counter may appear
7. Set the scratch disk to a non-system SSD in Preferences → Scratch Disks

## Firewall

```powershell
New-NetFirewallRule -DisplayName "PS block" -Direction Outbound -Program "C:\Program Files\Adobe\Adobe Photoshop 2026\Photoshop.exe" -Action Block
```

Removal: `Remove-NetFirewallRule -DisplayName "PS block"`.

## Troubleshooting

- Trial banner: patch arrived too late, repeat step 5
- Neural filters greyed: `models` from `patch` missing
- Camera Raw unavailable: patch one folder too high
- Flicker while scrolling: enable GPU compositing
