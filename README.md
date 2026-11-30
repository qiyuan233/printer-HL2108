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
- `current/brlaser.drv` — modified brlaser driver definition (A4 only, HWMargins 14, 300/600/1200 dpi)
- `current/local.convs` — forces PDF → CUPS Raster via gstoraster
- `current/center-raster` — CUPS Raster centering filter for iOS `fit` (300 dpi baseline)
- `current/brlaser-center` — wrapper: center-raster → rastertobrlaser
- `backup-2026-11-29/` — pre-change backup:
  - `printers.conf`
  - `cupsd.conf`
  - `HL1208.ppd` (300 dpi)
  - `lpoptions-before.txt`
- `AI-NOTES-HL1208.md` — full runbook: change history, driver notes, print-quality advice, backup/rollback.
- `docs/driver-repair-2026-11-28.md` — driver repair history and lessons (Chinese)
- `docs/device-and-versions-2026-11-28.txt` — measured device/CUPS data

## What changed

- **2026-11-28**: tried the official Brother PCL driver (red light; HL-1208 is PJL/HBP-only), then switched to brlaser + custom `center-raster` / `brlaser-center` filters and fixed iOS A4 discovery with `ReadyPaperSizes A4`. Details: `docs/driver-repair-2026-11-28.md`.
- **2026-11-29**: queue default resolution changed **300 → 600 dpi** with:
  ```bash
  sudo lpadmin -p HL1208 -o Resolution=600dpi
  ```
- The driver was **not** replaced; it remains brlaser 6.2.7.
- A full backup was taken before the change. Rollback commands are below.
- **2026-11-30**: printed a one-page A4 plan at 600×600 dpi; brlaser sent **381,358 bytes** to the printer (under the 1 MB limit); job completed successfully.
- **2026-11-30**: purged the unused official Brother i386 packages. Their `prerm` deleted the `HL1208` queue, so it was rebuilt with brlaser and the PPD filter was switched to `brlaser-center`; test job 56 passed at 600 dpi (14,190 bytes).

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

### Full rebuild from the driver definition (recommended)

```bash
sudo install -m 0644 current/brlaser.drv    /usr/share/cups/drv/brlaser.drv
sudo install -m 0644 current/local.convs    /usr/share/cups/mime/local.convs
sudo install -m 0755 current/center-raster  /usr/lib/cups/filter/center-raster
sudo install -m 0755 current/brlaser-center /usr/lib/cups/filter/brlaser-center
sudo cp current/cupsd.conf /etc/cups/cupsd.conf
sudo lpadmin -p HL1208 -E \
  -v "usb://Brother/HL-1208?serial=K6N580385" \
  -m "drv:///brlaser.drv/br1200.ppd" \
  -o printer-is-shared=true \
  -o Resolution=600dpi \
  -D "WiFi-Printer"

# The drv-generated PPD points at rastertobrlaser; switch it to the centering wrapper:
sudo sed -i 's|^\*cupsFilter:.*|*cupsFilter: "application/vnd.cups-raster 33 brlaser-center"|' /etc/cups/ppd/HL1208.ppd
sudo systemctl restart cups avahi-daemon
```

The PPD is generated from `current/brlaser.drv`; do not copy an old PPD over it when rebuilding.

## Verification

```bash
lpstat -p HL1208
sudo grep -i DefaultResolution /etc/cups/ppd/HL1208.ppd
sudo grep -E 'Job [0-9]+|HWResolution|Sent' /var/log/cups/error_log | tail -20
```

Expected: `*DefaultResolution: 600dpi`; brlaser log `HWResolution = 600 600`; `Sent N bytes` below 1 MB.

## Notes / caveats

- The printer has **1 MB** memory. Complex PDFs may exceed it; watch `Sent N bytes` and simplify or fall back to 300 dpi if needed.
- The official Brother Linux driver (LPR/CUPSwrapper 3.0.1-1, 2016, i386) was **purged on 2026-11-30**. It is PCL-based; HL-1208 only supports PJL/HBP, so it prints a red light. Its `prerm` also deletes the `HL1208` queue via `lpadmin -x HL1208`; if it is ever reinstalled and removed again, rebuild the queue with brlaser and restore the `brlaser-center` filter.
- `cupsd.conf` uses `WebInterface Yes`, `ServerAlias *`, and `Allow all` for `/`; admin locations require `@SYSTEM`. Keep CUPS on the LAN/firewall; do **not** expose port 631 to the internet.
- The printer serial number appears in `printers.conf` and `lpoptions-before.txt`; redact it if this repository is made public.
- No passwords or private keys are included.

## Print-quality tips

- Prefer text/vector PDFs for 600 dpi.
- Print at A4, 100%, headers/footers off.
- Check `/etc/cups/ppd/HL1208.ppd` before printing; queue default is global.
- For image-heavy PDFs, 300 dpi may be more reliable on this 1 MB printer.
- Phone photos / iOS screenshots: print at **300 dpi**; `center-raster` is tuned for 300 dpi (2362 px / 296 bytes-per-line). At 600 dpi it passes through and may not center narrow images.
