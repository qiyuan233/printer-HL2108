# HL-1208 驱动修复记录（2026-11-28）

本文整理自 2026-11-28 的 homeserver 配置备份，只保留与 Brother HL-1208 打印链路有关的部分。原始备份还包含 Caddy、Cockpit、Podman、Samba 等非打印机配置，未放入本仓库。

## 一句话结论

**官方 Brother Linux 驱动走 PCL，而 HL-1208 只支持 PJL/HBP，打印会亮红灯拒收；生产队列必须用 brlaser（HBP）+ 自定义 `center-raster` / `brlaser-center`。**

## 1. 硬件身份

| 项目 | 值 |
|---|---|
| 型号 | Brother HL-1208 |
| USB ID | `04f9:0073` |
| USB 序列号 | `K6N580385` |
| Device URI | `usb://Brother/HL-1208?serial=K6N580385` |
| DeviceID | `MFG:Brother;CMD:PJL,HBP;MDL:HL-1200 series;CLS:PRINTER;CID:Brother Laser Type3;` |
| 支持语言 | **PJL + HBP**，**不支持 PCL** |
| 机身内存 | **1 MB** |
| 引擎分辨率 | 600×600 dpi（1200 是软件增强） |

`CMD:PJL,HBP` 是关键：官方下载页给的是 PCL 驱动，数据发过去打印机不认，直接红灯。

## 2. 最终打印链路

```text
application/pdf / image/jpeg / text/plain
    ↓ mime.convs / local.convs
application/vnd.cups-raster        ← gstoraster（PDF/图片转 CUPS Raster）
    ↓ PPD *cupsFilter
brlaser-center                     ← 自定义 wrapper
    ├── center-raster              ← 窄位图两侧补白，水平居中
    └── rastertobrlaser            ← brlaser 6.2.7：CUPS Raster → HBP
    ↓
backend/usb → /dev/usb/lp0 → HL-1208
```

PPD 关键行：

```text
*cupsFilter: "application/vnd.cups-raster 33 brlaser-center"
```

## 3. 关键修复

### 3.1 官方 PCL 驱动不可用

2026-11-28 曾安装：

- `hl1208lpr:i386` 3.0.1-1
- `hl1208cupswrapper:i386` 3.0.1-1

官方驱动发送的是 PCL：

```text
@PJL SET RESOLUTION = 600
@PJL SET PAGEPROTECT = AUTO
&l4096a          ← PCL 申请 4MB RAM
*b1030m2315w
```

但 HL-1208 的 DeviceID 里只有 `PJL,HBP`，没有 PCL，打印机红灯拒收。试过把分辨率改 300、`PAGEPROTECT` 改 OFF、`&l4096a` 改 `&l512a`，全部无效。

**结论：不要用官方 PCL 驱动建 HL1208 队列。** 截至 2026-11-30，主机上这两个 i386 包仍然处于已安装状态，但生产队列没有使用它们。官方 `.deb` 只在 2026-11-28 备份里，本仓库不收录厂商二进制。

### 3.2 iOS 只看到 Letter：`ReadyPaperSizes A4`

CUPS 未设置 `ReadyPaperSizes` 时，会按 locale 推断默认纸张。`LANG=en_US.UTF-8` 会得到 Letter，导致 `media-ready` 只有 Letter/Legal 等，不包含 A4。

- iOS AirPrint 读的是 **`media-ready`**
- Android Mopria 读的是 `media-supported`

PPD 只有 A4 时，A4 不在 `media-ready` 列表里 → iPhone 打印页只显示 Letter。

修法：`/etc/cups/cupsd.conf` 加一行：

```text
ReadyPaperSizes A4
```

然后重启 CUPS。当前仓库的 `current/cupsd.conf` 已包含这一行。

### 3.3 iOS `fit` 不居中：`center-raster` + `brlaser-center`

| 客户端 | `print-scaling` | `cupsWidth` | 占纸宽 | 结果 |
|---|---|---|---|---|
| Android | `none` | 2362 px | 100% | 正常 |
| iOS | `fit` | 1560 px | 66% | 靠左 |

iOS 的 `fit` 只做等比缩放，不做水平居中；brlaser 从页面左上角开始逐行输出，于是内容偏左。客户端传来的 `print-scaling` 优先级高于 PPD 的 `*DefaultPrintScaling`，服务端改不掉。

解法：在 `rastertobrlaser` 之前插入 `center-raster`，把窄位图两侧补 0，撑到 300dpi 下 A4 可打印区宽度：

- `TARGET_W = 2362`
- `TARGET_BPL = 296`

`brlaser-center` 是 CUPS filter wrapper，负责把数据喂给 `center-raster`，再交给 `rastertobrlaser`。

注意：从 `brlaser.drv` 重新生成 PPD 时，`*cupsFilter` 默认是 `rastertobrlaser`，必须手动改成 `brlaser-center`，否则上面的居中逻辑不会生效。

**重要限制：** 这两个脚本是按 **300 dpi** 写死的。600 dpi 的文本/全宽 PDF 会走“已经够宽，原样透传”的分支，没问题；但 600 dpi 下窄图（例如 iPhone 截屏）的 `bytesPerLine` 也可能大于 296，`center-raster` 会误判为“已够宽”，不再补白居中。**手机照片/iPhone 截屏建议按 300 dpi 打；600 dpi 用于文本/PDF 计划表。**

CUPS Raster v3 头字段偏移（实测）：

```text
0    sync "3SaR"
280  HWResolution x
284  HWResolution y
376  cupsWidth         (uint32 LE)
380  cupsHeight        (uint32 LE)
396  cupsBytesPerLine  (uint32 LE)
头总长 1800 字节
```

### 3.4 `brlaser.drv` 修改

`/usr/share/cups/drv/brlaser.drv` 做了三处修改：

1. **`HWMargins 14 14 14 14`**（14pt = 4.94mm，四边对称）。
   - drv 语法里不能写 `*HWMargins`。
   - drv 里不能加 `#` 注释行，否则 `cups-driverd failed to get PPD file`。
2. **只保留 A4**：`HL-1200 series` 块的 MediaSize 只留 `*MediaSize A4`，删掉 A5/A6/B5/B6/EnvC5/EnvMonarch/EnvDL/Executive/Legal/Letter。
3. **在 `HL-1200 series` 块里启用 300dpi**：
   ```text
   Resolution k 1 0 0 0 "300dpi/300 DPI"
   ```
   brlaser.drv 第 40 行的 300dpi 是全局注释，只在个别型号块里生效；HL-1200 series 原块只有 600/1200。

修改后重建 PPD：

```bash
sudo lpadmin -p HL1208 -m "drv:///brlaser.drv/br1200.ppd"
```

### 3.5 `local.convs` 强制 gstoraster

brlaser 只吃 CUPS Raster（`3SaR`），而 `pdftoraster` 可能吐 PWG Raster，brlaser 会报 `Bogus raster data`。本机用 `local.convs` 把 gstoraster 的 cost 压到 50，确保 CUPS 优先选它：

```text
application/vnd.cups-pdf  application/vnd.cups-raster  50  gstoraster
application/pdf           application/vnd.cups-raster  50  gstoraster
```

### 3.6 1 MB 内存限制

| 内容 | 纸张 | 分辨率 | 发给 USB 的字节 | 占 1MB | 结果 |
|---|---|---|---|---|---|
| 手机照片 | Legal | 300dpi | 886,625 | 85% | 红灯/无输出 |
| 手机照片 | Legal | 300dpi | 924,496 | 88% | 红灯/无输出 |
| 桌面照片 | A4 | 300dpi | 191,238 | 18% | 成功 |
| 纯文本 | A4 | 600dpi | 16,921 | 1.6% | 成功 |
| 手机照片 | A4 | 300dpi | 256,870 | 24% | 成功 |
| iPhone 截屏（补白后） | A4 | 300dpi | 178,312 | 17% | 成功 |

**经验：超过约 85% 内存就很可能失败。** 打印后看 CUPS 日志的 `Sent N bytes`；接近/超过 1 MB 就降分辨率或简化内容。

## 4. 常见故障排查

### 红灯先查 PJL 状态，不要先怀疑驱动

```bash
sudo modprobe usblp
printf '\x1b%%-12345X@PJL INFO STATUS\r\n\x1b%%-12345X\r\n' > /dev/usb/lp0
timeout 3 cat /dev/usb/lp0
```

- 正常待机：`CODE=40000`，`DISPLAY="SLEEP"`，`ONLINE=TRUE`
- 卡纸/离线：`CODE=44115`，`DISPLAY="JAM INSIDE 1"`，`ONLINE=FALSE` → 任何数据都会被拒收，先处理纸张

### `/dev/usb/lp0` 反复消失是正常的

CUPS 的 `backend/usb` 用 libusb 独占 USB 接口，`dmesg` 里 `usblp0: removed` / `usblp 1-1:1.0: usblp0: USB Bidirectional printer` 来回切换是正常现象。打印任务运行时读不到设备也正常。

### `cupsctl --debug-logging` 会让 CUPS 崩溃

日志里会出现：

```text
E [...] Scheduler shutting down due to program error.
```

紧跟 `PUT /admin/conf/cupsd.conf ... Installing config file`。改日志级别要直接编辑 `/etc/cups/cupsd.conf` 的 `LogLevel`，再 `systemctl restart cups`。

### `sed` 替换串里的 `&`

`s/&l4096a/&l512a/` 会输出 `&l4096al512a`（`&` 代表整个匹配）。要写：

```bash
sed 's/\&l4096a/\&l512a/'
```

## 5. 三种客户端差异（简表）

| 项目 | Android | iOS | Windows |
|---|---|---|---|
| 发现方式 | Mopria / `com.android.bips` | AirPrint / Bonjour | SMB 或 IPP |
| 读的 CUPS 属性 | `media-supported` | **`media-ready`** | 不敏感 |
| 典型问题 | 显示“未知（横向）”卡住 | 只列 Letter；`fit` 不居中 | IPP 端口建不出来；SMB 匿名被拒 |
| 处理 | 清 bips/printspooler 缓存，重进打印页 | `ReadyPaperSizes A4` + `center-raster` | 用 SMB `printui /in`；`guest ok = no` + `valid users` |

Windows 走 SMB 的大致命令（密码用占位符）：

```powershell
cmdkey /add:192.168.1.11 /user:zeng /pass:<密码>
net use \\192.168.1.11\IPC$ /user:zeng <密码> /persistent:yes
rundll32 printui.dll,PrintUIEntry /in /n "\\192.168.1.11\HL1208"
```

`Add-Printer -ConnectionName` 可能报参数无效，Windows 上用 `printui /in` 更可靠。

## 6. 从本仓库恢复打印链路

前提包：

```bash
sudo apt-get install -y cups cups-client cups-filters printer-driver-brlaser \
  avahi-daemon avahi-utils
```

复制驱动/filter：

```bash
sudo install -m 0644 current/brlaser.drv    /usr/share/cups/drv/brlaser.drv
sudo install -m 0644 current/local.convs    /usr/share/cups/mime/local.convs
sudo install -m 0755 current/center-raster  /usr/lib/cups/filter/center-raster
sudo install -m 0755 current/brlaser-center /usr/lib/cups/filter/brlaser-center
```

重建队列（PPD 由 drv 生成，不要直接拷 PPD）：

```bash
sudo lpadmin -p HL1208 -E \
  -v "usb://Brother/HL-1208?serial=K6N580385" \
  -m "drv:///brlaser.drv/br1200.ppd" \
  -o printer-is-shared=true \
  -o Resolution=600dpi \
  -D "WiFi-Printer"

# drv 生成的 PPD 默认指向 rastertobrlaser，必须改成居中包装层
sudo sed -i 's|^\*cupsFilter:.*|*cupsFilter: "application/vnd.cups-raster 33 brlaser-center"|' /etc/cups/ppd/HL1208.ppd
sudo systemctl restart cups avahi-daemon
```

验证：

```bash
lpoptions -p HL1208 -l | grep -E 'PageSize|Resolution'
ipptool -tv ipp://localhost:631/printers/HL1208 get-printer-attributes.test \
  | grep -E 'media-ready|printer-resolution-supported|printer-uuid|printer-device-id'
```

期望看到 `media-ready = iso_a4_210x297mm`、`printer-resolution-supported` 包含 300/600/1200。

## 7. 文件对应

- `current/brlaser.drv` — 改好的 brlaser 驱动定义（A4、HWMargins 14、300/600/1200）
- `current/local.convs` — PDF/图片 → CUPS Raster 的 gstoraster 规则
- `current/center-raster` — 补白居中 filter（300dpi 基准）
- `current/brlaser-center` — center-raster → rastertobrlaser 的 wrapper
- `current/HL1208.ppd` — 当前 600dpi PPD（带 `brlaser-center`）
- `backup-2026-11-29/HL1208.ppd` — 300dpi 备份（与 2026-11-28 修复完成时的 PPD 相同）
- `docs/device-and-versions-2026-11-28.txt` — 当时的 CUPS 属性、包版本、端口等实测数据

## 8. 时间线

- **2026-11-28**：排查官方 PCL 驱动（亮红灯）→ 改用 brlaser + 自定义 filter；完成 Android/iOS/Windows 三端；默认 300dpi，iOS 居中。
- **2026-11-29**：为打印文本计划表，把队列默认分辨率从 300dpi 改为 **600dpi**；驱动未换，filter/drv 保持 11-28 版本。
- **2026-11-30**：600dpi 打印 1 页 A4 计划表成功，brlaser 最终发送 381,358 字节（<1MB）。
- **2026-11-30**：卸载官方 i386 包（`hl1208lpr` / `hl1208cupswrapper`）。卸载脚本的 `lpadmin -x HL1208` 删除了队列；随后用 brlaser 重建，并把 PPD 的 `cupsFilter` 改回 `brlaser-center`；测试 Job 56 在 600×600 dpi 下成功，发送 14,190 字节。
