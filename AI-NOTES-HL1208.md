# HL-1208 / CUPS 备注（给后续 AI）

最后更新：2026-11-29
位置：主机 homeserver 的 `/etc/cups/AI-NOTES-HL1208.md`
说明：本文件只是运行备注，**不是 CUPS 配置文件**；CUPS 不会读取它。请不要删除。

## 0. 先看结论

- 打印机：Brother HL-1208，黑白激光，USB 接在 homeserver（用户 zeng）。
- CUPS：2.4.10；队列名 `HL1208`；Shared。
- 当前驱动：`Owl-Maintain/brlaser v6.2.7 (grayscale)`，**不是** Brother 官方驱动。
- 队列当前默认分辨率：**600dpi**（2026-11-29 由 300dpi 临时改，已实测成功）。
- 打印机内存：**1MB**；官方规格 600×600 dpi、GDI、USB 2.0。
- 改驱动/队列前，先备份 `/etc/cups/printers.conf`、`/etc/cups/cupsd.conf`、`/etc/cups/ppd/HL1208.ppd`。
- 不要在本文件写密码/密钥；CUPS 管理登录用主机账号 zeng，密码由用户保管。

## 1. 链路

平板/电脑 → `ipps://192.168.1.11:631/printers/HL1208`（CUPS）→ brlaser 驱动 → USB → HL-1208。

- CUPS Web：`https://192.168.1.11:631/printers/HL1208`
- 管理操作：Administration → Set Default Options，需要 CUPS Basic 登录（主机账号）。
- USB：`usb://Brother/HL-1208?serial=K6N580385`

## 2. 当前状态与测试

- 2026-11-29 09:40:17，Job 47：brlaser 日志 `page header: HWResolution = 600 600`，最终送打印机 **189,528 字节**，打印机 idle。
- 客户端任务参数里仍可能带 `printer-resolution=300x300dpi`，但 PPD 默认 600 生效。
- 之前的 Job 44/45/46 是 300dpi（日志 `HWResolution = 300 300`）。
- 结论：这台 1MB 打印机可以打 600dpi 的文本+浅灰水印页面；复杂 PDF 仍需逐单确认。

## 3. 改分辨率 / 回滚

```bash
# 改 600dpi
sudo lpadmin -p HL1208 -o Resolution=600dpi

# 回滚 300dpi
sudo lpadmin -p HL1208 -o Resolution=300dpi

# 验证
sudo grep -i DefaultResolution /etc/cups/ppd/HL1208.ppd
```

- 队列默认是全局的，会影响所有打印任务；改前确认。
- 也可以在 CUPS Web UI 的 Set Default Options 里改 Resolution。

## 4. 备份

2026-11-29 改 600dpi 前的完整备份：

- 主机：`/home/zeng/printing-backup-20261129/`
  - `printers.conf`、`cupsd.conf`、`HL1208.ppd`、`lpoptions-before.txt`
- 容器副本：`/workspace/printing-backup-20261129/host-full-20261129/`

回滚方式：把 PPD 覆盖回 `/etc/cups/ppd/HL1208.ppd`，再 `sudo systemctl restart cups`；或者直接用上面的 `lpadmin -o Resolution=300dpi`。

## 5. 官方驱动（2026-11-30 已卸载）

- 2026-11-28 排查时安装了 Brother 官方 Linux 驱动：LPR **3.0.1-1** + CUPSwrapper **3.0.1-1**（2016-02-05，**i386 32 位**）；**2026-11-30 已 `apt-get purge` 卸载**，`dpkg -l` 中不再有 `hl1208*` 包。
- **卸载陷阱**：`hl1208cupswrapper.prerm` 会执行 `lpadmin -x HL1208`，直接删掉当前队列。卸载后必须用 brlaser 重建队列，并把 PPD 的 `*cupsFilter` 改成 `brlaser-center`（drv 默认生成的是 `rastertobrlaser`）。
- 官方驱动走 **PCL**（`@PJL ... &l4096a` 等），HL-1208 的 DeviceID 是 `CMD:PJL,HBP`，**不支持 PCL**；实测打印红灯/拒收。改 300dpi、`PAGEPROTECT`、`&l512a` 都无效。
- 生产队列只用 brlaser 的 `drv:///brlaser.drv/br1200.ppd`；**不要把队列指向官方 PPD**。
- 官方 `.deb` 在 2026-11-28 备份的 `hsbackup/brother/debs/` 里，仅供研究；本仓库不收录厂商二进制。
- 官方页面：
  - 规格：<https://support.brother.com/g/b/spec.aspx?c=cn&lang=zh&prod=hl1208_cn>
  - Linux deb 驱动：<https://support.brother.com/g/b/downloadlist.aspx?c=cn&lang=zh&prod=hl1208_cn&os=128&flang=English>
  - Windows 驱动：<https://support.brother.com/g/b/downloadlist.aspx?c=cn&lang=zh&prod=hl1208_cn&os=93>
  - 64 位 Linux 说明：<https://support.brother.com/g/b/faqendbranchprintable.aspx?c=in&lang=en&prod=hl1201_as&faqid=faq00100678_000&printable=true>

## 6. PDF 打印效果差的原因与建议

原因：

1. 队列之前默认 300dpi（现已 600）；PDF 被驱动栅格化，文字/图形边缘软。
2. 打印机是 GDI + 1MB 内存：复杂 PDF 要靠驱动压缩，灰阶/彩色会半色调成点阵。
3. brlaser 旧版在 600dpi/部分 PDF 上有已知问题（v5/v6 修复过；当前 6.2.7 较新，但仍非官方驱动）。
4. 打印对话框的“适应页面”缩放会降低有效分辨率。

建议：

- 文本/矢量 PDF：600dpi，100%，关闭缩放；先打一页。
- 图片/复杂 PDF：300dpi 更稳，或先在电脑上降采样/作为图像打印。
- 每个任务都在 CUPS 日志确认 `HWResolution` 和 `Sent ... bytes`；接近/超过 1MB 就回 300dpi 或简化内容。
- 打印前确认 `/etc/cups/ppd/HL1208.ppd` 的 `DefaultResolution`。

## 7. 日志 / 验证命令

```bash
sudo tail -250 /var/log/cups/error_log | grep -E 'Job|HWResolution|Sent'
lpstat -W completed -o | tail
lpstat -p HL1208
```

- 最终送打印机字节数：日志里的 `[Job xx] Sent N bytes`。
- 当前队列默认：`sudo grep -i DefaultResolution /etc/cups/ppd/HL1208.ppd`。

## 8. 计划打印模板

- 女儿每周计划表交付物是 **A4 PDF**（Chromium `--print-to-pdf`）；用户 2026-11-30 明确要 PDF（家里/公司都能打开），不做网页预览。
- 第一周 PDF：`https://192.168.1.11/ClaudeCode/plan-week1-2026-11-30_12-06.pdf`（局域网）；隧道/Tailscale 用 `https://100.90.82.119/ClaudeCode/plan-week1-2026-11-30_12-06.pdf`；路径不变，按当前访问地址给（单页 A4，约 700KB，600dpi 队列）。
- 归档：`/workspace/plan-archive/2026-11-30_12-06/`（PDF、源 HTML、600 PPI 图）。
- 模板：`/workspace/plan-archive/template/`；标题按周递增（第一周→第二周）；每天含「励步打卡」+「古诗默写」列（每天两首，周五除外）；下周只改日期/课次/周次。

## 9. 注意

- 不要直接替换驱动；先备份、建测试队列、验证。
- 改完用测试页确认；记录 Job ID、`HWResolution`、`Sent bytes`。
- 本文件不含任何密码/密钥。
