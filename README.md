# salvage-diag
Eski donanımlar ve Linux için tek komutluk sistem, UEFI/BIOS ve disk tanı scripti.
# salvage-diag

Lightweight Linux diagnostic script for legacy hardware, rescue sessions, and quick troubleshooting.

## What It Checks
- Kernel, OS release, and firmware mode (`UEFI` with bit width or `Legacy BIOS`)
- CPU model, core count, and memory (`free -h`)
- Disks and partitions (`lsblk` / `df -h`)
- Root and home free space
- Network interfaces and connected USB devices

## Usage

```bash
chmod +x salvage-diag.sh
./salvage-diag.sh
```

Save a timestamped report to disk:

```bash
./salvage-diag.sh --save
```

## Notes
- Read-only diagnostics; does not modify partitions or firmware settings.
- Part of the `SYS-SALVAGE` open-source recovery toolkit.
