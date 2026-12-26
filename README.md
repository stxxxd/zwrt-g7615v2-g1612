# ZWRT 自建编译仓 — ZTE ZXHN G7615V2 联通版

基于 **fxfall/ZWRT 官方 `next`** 的 G7615V2 自定义构建，专为**联通 G7615V2（vid=77）**准备。

## 这个仓库做了什么

- 直接用 fxfall/ZWRT 官方 `next`，
  **不叠加任何第三方补丁**。
- 提供一份定制 `.config`（`configs/g7615v2.config`），在官方默认套件基础上加上：
  PassWall（含 Hysteria）、iStore、UPnP、网络唤醒、DDNS（Cloudflare）、DiskMan 磁盘管理，
  以及 zte-audit / zte-miniolt。
- 提供两条独立的编译工作流，并默认**自动追上游 `next` 最新提交**（想锁定复现再手动填 SHA）。

## 两条编译工作流

| 工作流 | 用途 | 产物 |
|---|---|---|
| **Build ZWRT Firmware** | 全量正式固件 | `*-squashfs-sysupgrade.bin` + 大 `*-initramfs.itb` |
| **Build Minimal Initramfs** | 精简 initramfs（去掉大包防 OOM） | 仅 `<20M` 的 `*-initramfs.itb` |

> **为什么有精简 initramfs**：G7615V2 只有 512M 内存，全量版把 PassWall
> (Xray/Sing-box/Hysteria) + iStore 等编进 initramfs 后解压 >180M，`cp -pr /* /new_root`
> 会触发 OOM。精简版只保留光猫本体（PON/FTTR/Wi-Fi/NPU）+ 诊断工具，用于 TTL 首刷 / 救砖 / 诊断。

## 怎么编译

1. **Fork 本仓库** 到你的 GitHub 账号。
2. 进 **Actions**，选对应工作流 → **Run workflow**：
   - `zwrt_ref`：**留空** = 自动追 fxfall/ZWRT `next` 最新 HEAD（推荐日常用）；
     想锁定复现时填提交 SHA（40 位完整或短 SHA 均可，短 SHA 会自动展开）。
   - `config_file`：默认 `configs/g7615v2.config`。
   - `with_istore`：默认 `true`。
3. 等待编译（首次 45~90 分钟，ccache 命中后快很多），去 **Releases** 下载产物。

产物命名：
- `zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin`（正式固件，写闪存）
- `zwrt-zte-zx279133-zte_g7615v2-initramfs.itb`（内存引导 / 首刷 / 救砖）

## 刷机（TTL + TFTP 五步）

与本机联通 G7615V2（V3.0.5P1T3）实测一致的流程，见 `docs/` 与官方
`fxfall/ZWRT` `docs/flashing/ttl-flash-g7615v2.md`。要点：

1. 3.3V TTL 只接 TX/RX/GND，115200 8N1；PC 静态 IP `192.168.1.100`（本机实测 `.239` 亦可，U-Boot 里 `setenv serverip` 对齐即可）。
2. 打断 U-Boot → `tftpboot initramfs.itb` 纯内存试跑 → 备份 `mtd0~5,8`。
3. `ubidetach -m 7; ubiformat /dev/mtd7 -y; sysupgrade -n /tmp/xxx.bin`。
4. 重启抢 U-Boot：`setenv mtdparts/initrd_high/bootcmd` + `saveenv` + `reset`。

> 刷前完整备份原厂 `mtd0-8`（含 `0x280000` env 块）是救砖命根，务必留档。

## G1612 从光猫使用说明

- **光纤 FTTR**：主猫下行光口（蓝口）经分光器 → G1612 的 PON 口，两端复位后自动配对。
  注意光强：直连约 -6 dBm 会过载，建议每跳加 13~15 dB 衰减（1:8 分光器或 10 dB 衰减器）。
- **网线回传 / 原厂从猫纳管**：G1612(-C) 保持原厂从模式固件（不刷 ZWRT），主猫侧由
  **zmesh（ZMesh 主控中心）** 通过 `zte_oem` 模块的 **RoomPON（TCP 23003/23002）** 通道纳管。
  本仓库已默认编入 `luci-app-zmesh` / `zmeshd` / `zmesh-ctl`（中兴平台自动带 RoomPON 模块，
  PR #612 已修 G1612-C 注册格式，需追 `next ≥ 598273c8d3`）。刷机后需手动启用 RoomPON：
  `uci set zmesh.roompon=roompon && uci set zmesh.roompon.enabled=1 && uci commit zmesh`，
  然后 `/etc/init.d/zmeshd enable && /etc/init.d/zmeshd reload`，G1612-C 重新上电登记。
- 注：旧栈 `zte-meshd` 已随 ZWRT 演进为 zmesh 新栈；G1612(-C) 原厂从猫走 RoomPON 注册，
  不依赖 EasyMesh（prplmesh）的 WSC 握手（prplmesh 只负责标准 OpenWrt EasyMesh 设备）。

## 常见问题

- 编译失败：进 Actions 看 `Build firmware` 末尾日志；上游 next 迭代快，重新 Run 一次（追最新）通常可解。
- `#496 not found` 报错：说明你填的 `zwrt_ref` 早于 PR #496 合入（`5ca28be9ca`），清空 `zwrt_ref` 追最新即可。
- `couldn't find remote ref` 报错：`git fetch` 不接受缩写 SHA；留空或用完整 SHA（工作流已能自动展开短 SHA）。
- 联通 PON 注册：XGPON 走 OMCI 直接发 `G7615V2` 型号；EPON 局端若校验短型号才需 `pon.main.onu_model='6152'`。
