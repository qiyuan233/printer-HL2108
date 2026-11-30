# Brother HL-1208 CUPS 配置

[English](README.md) | **中文**

> 说明：仓库名是 `printer-HL2108`，但打印机实际型号是 **Brother HL-1208**。

本仓库保存一台通过 USB 连接到家服务器的 Brother HL-1208 黑白激光打印机的 CUPS 服务配置、打印队列配置、PPD/驱动设置和修改说明。

## 硬件 / 软件

- 打印机：**Brother HL-1208**（GDI，1 MB 内存，600×600 dpi）
- 连接方式：USB
- CUPS：**2.4.10**
- 驱动：**Owl-Maintain/brlaser v6.2.7（灰度）**，不是 Brother 官方驱动
- 打印队列：`HL1208`
- 默认分辨率：**600 dpi**（2026-11-29 从 300 dpi 修改）
- 纸张：A4

## 目录说明

- `current/printers.conf` — 当前打印队列配置（600 dpi）
- `current/cupsd.conf` — 当前 CUPS 服务配置
- `current/HL1208.ppd` — 当前 PPD，`*DefaultResolution: 600dpi`
- `current/brlaser.drv` — 改好的 brlaser 驱动定义（只保留 A4、HWMargins 14、300/600/1200 dpi）
- `current/local.convs` — 强制 PDF → CUPS Raster（gstoraster）
- `current/center-raster` — iOS `fit` 的 CUPS Raster 补白居中 filter（300 dpi 基准）
- `current/brlaser-center` — center-raster → rastertobrlaser 的 wrapper
- `backup-2026-11-29/` — 修改前的备份：
  - `printers.conf`
  - `cupsd.conf`
  - `HL1208.ppd`（300 dpi）
  - `lpoptions-before.txt`
- `AI-NOTES-HL1208.md` — 完整运行说明：修改记录、驱动说明、打印质量建议、备份/回滚步骤。
- `docs/driver-repair-2026-11-28.md` — 驱动修复过程与踩坑记录（中文）
- `docs/device-and-versions-2026-11-28.txt` — 当时的设备/CUPS 实测数据

## 修改内容

- **2026-11-28**：尝试官方 Brother PCL 驱动（打印机亮红灯；HL-1208 只支持 PJL/HBP），之后改用 brlaser + 自定义 `center-raster` / `brlaser-center`，并用 `ReadyPaperSizes A4` 修复 iOS 只看到 Letter 的问题。详见 `docs/driver-repair-2026-11-28.md`。
- **2026-11-29**：把队列默认分辨率从 **300 dpi 改成 600 dpi**：
  ```bash
  sudo lpadmin -p HL1208 -o Resolution=600dpi
  ```
- **没有更换驱动**，仍然是 brlaser 6.2.7。
- 修改前做了完整备份，回滚命令见下文。
- **2026-11-30**：以 600×600 dpi 打印了一页 A4 计划表；brlaser 最终向打印机发送 **381,358 字节**（低于 1 MB 限制），任务成功完成。
- **2026-11-30**：卸载了不再使用的 Brother 官方 i386 包。它的 `prerm` 会执行 `lpadmin -x HL1208` 删除队列，因此卸载后已用 brlaser 重建，并把 PPD 的 `*cupsFilter` 改回 `brlaser-center`；测试 Job 56 在 600 dpi 下成功，发送 14,190 字节。

## 恢复 / 回滚

快速回滚到 300 dpi：

```bash
sudo lpadmin -p HL1208 -o Resolution=300dpi
```

完整恢复（谨慎操作，注意文件所有者和权限）：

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

### 从驱动定义完整重建（推荐）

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

# drv 生成的 PPD 默认指向 rastertobrlaser，要改成居中包装层：
sudo sed -i 's|^\*cupsFilter:.*|*cupsFilter: "application/vnd.cups-raster 33 brlaser-center"|' /etc/cups/ppd/HL1208.ppd
sudo systemctl restart cups avahi-daemon
```

PPD 由 `current/brlaser.drv` 现场生成；重建时不要把旧 PPD 直接覆盖回去。

## 验证

```bash
lpstat -p HL1208
sudo grep -i DefaultResolution /etc/cups/ppd/HL1208.ppd
sudo grep -E 'Job [0-9]+|HWResolution|Sent' /var/log/cups/error_log | tail -20
```

预期结果：`*DefaultResolution: 600dpi`；brlaser 日志出现 `HWResolution = 600 600`；`Sent N bytes` 低于 1 MB。

## 注意事项

- 打印机只有 **1 MB** 内存。复杂 PDF 可能超过限制；注意看 `Sent N bytes`，必要时简化内容或回退到 300 dpi。
- Brother 官方 Linux 驱动（LPR/CUPSwrapper 3.0.1-1，2016 年，i386）已于 **2026-11-30 卸载**。它走 PCL；HL-1208 只支持 PJL/HBP，会亮红灯拒收。它的 `prerm` 还会执行 `lpadmin -x HL1208` 删除队列；如果以后再次安装并卸载，必须用 brlaser 重建队列，并把 PPD 的 `*cupsFilter` 改回 `brlaser-center`。
- `cupsd.conf` 使用了 `WebInterface Yes`、`ServerAlias *`，并且 `/` 是 `Allow all`；管理路径需要 `@SYSTEM` 认证。请把 CUPS 限制在局域网/防火墙内，**不要**把 631 端口暴露到公网。
- `printers.conf` 和 `lpoptions-before.txt` 里包含打印机序列号；如果仓库以后转为公开，请先脱敏。
- 仓库中不包含任何密码或私钥。

## 打印建议

- 600 dpi 优先使用文本/矢量 PDF。
- 打印时选择 A4、100%，关闭页眉页脚。
- 打印前确认 `/etc/cups/ppd/HL1208.ppd` 的默认分辨率；队列默认值会影响所有打印任务。
- 图片较多的 PDF 在这台 1 MB 打印机上，300 dpi 可能更稳定。
- 手机照片 / iPhone 截屏：建议 **300 dpi**；`center-raster` 按 300 dpi（2362 px / 296 bytes-per-line）写死。600 dpi 下它会“够宽就透传”，窄图可能不再补白居中。
