# Brother HL-1208 CUPS configuration

**English** | [中文](README.zh-CN.md)

> Note: the repository is named `printer-HL2108`, but the printer model is **Brother HL-1208**.

This repository keeps the CUPS server configuration, printer queue configuration, PPD/driver settings, and change notes for a Brother HL-1208 monochrome laser printer connected by USB to a home server.

## Hardware / software

- Printer: **Brother HL-1208** (GDI, 1 MB memory, 600×600 dpi engine)
- Connection: USB
- CUPS: **2.4.10**
- Driver: **Owl-Maintain/brlaser v6.2.7 (grayscale)** — not the official Brother driver
- Queue: `HL1208`
- Default resolution: **600 dpi** (changed from 300 dpi on 2026-11-29)
- Paper: A4

## Contents

- `current/printers.conf` — current queue configuration (600 dpi)
- `current/cupsd.conf` — current CUPS server configuration
- `current/HL1208.ppd` — current PPD; `*DefaultResolution: 600dpi`
- `backup-2026-11-29/` — pre-change backup:
  - `printers.conf`
  - `cupsd.conf`
  - `HL1208.ppd` (300 dpi)
  - `lpoptions-before.txt`
- `AI-NOTES-HL1208.md` — full runbook: change history, driver notes, print-quality advice, backup/rollback.

## What changed

- **2026-11-29**: queue default resolution changed **300 → 600 dpi** with:
  ```bash
  sudo lpadmin -p HL1208 -o Resolution=600dpi
  ```
- The driver was **not** replaced; it remains brlaser 6.2.7.
- A full backup was taken before the change. Rollback commands are below.
- **2026-11-30**: printed a one-page A4 plan at 600×600 dpi; brlaser sent **381,358 bytes** to the printer (under the 1 MB limit); job completed successfully.

## Restore / rollback

Quick rollback to 300 dpi:

```bash
sudo lpadmin -p HL1208 -o Resolution=300dpi
```

Full restore (use with care; check ownership/modes):

```bash
sudo systemctl stop cups
sudo cp backup-2026-11-29/HL1208.ppd   /etc/cups/ppd/HL1208.ppd
sudo cp backup-2026-11-29/printers.conf /etc/cups/printers.conf
sudo cp backup-2026-11-29/cupsd.conf    /etc/cups/cupsd.conf
sudo chown root:lp /etc/cups/ppd/HL1208.ppd /etc/cups/printers.conf /etc/cups/cupsd.conf
sudo chmod 0640 /etc/cups/ppd/HL1208.ppd /etc/cups/cupsd.conf
sudo chmod 0600 /etc/cups/printers.conf
sudo systemctl start cups
```

## Verification

```bash
lpstat -p HL1208
sudo grep -i DefaultResolution /etc/cups/ppd/HL1208.ppd
sudo grep -E 'Job [0-9]+|HWResolution|Sent' /var/log/cups/error_log | tail -20
```

Expected: `*DefaultResolution: 600dpi`; brlaser log `HWResolution = 600 600`; `Sent N bytes` below 1 MB.

## Notes / caveats

- The printer has **1 MB** memory. Complex PDFs may exceed it; watch `Sent N bytes` and simplify or fall back to 300 dpi if needed.
- The official Brother Linux driver (LPR/CUPSwrapper 3.0.1-1, 2016, i386) is **not installed**. brlaser already supports 600 dpi.
- `cupsd.conf` uses `WebInterface Yes`, `ServerAlias *`, and `Allow all` for `/`; admin locations require `@SYSTEM`. Keep CUPS on the LAN/firewall; do **not** expose port 631 to the internet.
- The printer serial number appears in `printers.conf` and `lpoptions-before.txt`; redact it if this repository is made public.
- No passwords or private keys are included.

## Print-quality tips

- Prefer text/vector PDFs for 600 dpi.
- Print at A4, 100%, headers/footers off.
- Check `/etc/cups/ppd/HL1208.ppd` before printing; queue default is global.
- For image-heavy PDFs, 300 dpi may be more reliable on this 1 MB printer.
