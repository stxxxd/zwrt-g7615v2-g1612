# ZWRT 自建编译仓 — ZTE ZXHN G7615V2（联通版 · 光纤接 G1612）

本仓库是 `zlr1/zwrt-g7615v2` 的衍生版，专为**联通 G7615V2（vid=77）**准备，
目标：产出**能通过下行 FTTR 光口对接原厂 G1612 从光猫**的 ZWRT 固件。

## 与 zlr1/zwrt-g7615v2 的差异（关键）

| 项 | zlr1（r13） | 本仓库 |
|---|---|---|
| 上游基线 | fxfall/ZWRT next（12-19 前） | fxfall/ZWRT next，**默认自动追最新 HEAD**（PR #496 及后续 FTTR 修复早已合入） |
| FTTR 下行修复 | 叠加 `patches/v2-serdes/`（旧 PR #275 移植，仅改 2 字） | **删除该补丁**，直接用官方已合入的 **PR #496**（完整寄存器集 1.244G 接收机修复） |
| G1612 光纤对接 | ❌ 会卡 `OMCI timeout` | ✅ #496 让原厂 G1612 可 O5 + OMCI_SYNCED |
| 插件 | PassWall/iStore/UPnP/DDNS/DiskMan | 同左（配置原样保留） |

### 为什么删掉 `patches/v2-serdes/`
- zlr1 的补丁移植自已关闭未合并的 PR #275，只改 `trdis=0x2`、`delcfg=0x2fab5983` 两个字，
  实测在 G1612 上仍会在 O5 后卡 `OMCI timeout`。
- 官方 PR #496 用 notCoder001 从原厂驱动逆出的**完整寄存器集**
  （`0x03004a`/`0x030224=0x3f173019`/`0x030290`/`0x030291`/`0x030225=0x142ca637`/`0x030251[18]`），
  才是让 G1612 稳定上线的修复，已合入 `next`。
- 保留旧补丁会与新基线的 DTS 属性冲突，导致 `git apply` 失败。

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

> 刷前完整备份原厂 `mtd0~5,8`（含 `0x280000` env 块）是救砖命根，务必留档。

## G1612 从光猫使用说明

- **光纤 FTTR**：主猫下行光口（蓝口）经分光器 → G1612 的 PON 口，两端复位后自动配对。
  注意光强：直连约 -6 dBm 会过载，建议每跳加 13~15 dB 衰减（1:8 分光器或 10 dB 衰减器）。
- **网线回传**：G1612 LAN 口 → 主猫 LAN，zte-meshd 零配置自动纳管（与 PON 层无关）。
- G1612 本身**保持原厂从模式固件**，不需要（也没有）刷 ZWRT。

## 常见问题

- 编译失败：进 Actions 看 `Build firmware` 末尾日志；上游 next 迭代快，重新 Run 一次（追最新）通常可解。
- `#496 not found` 报错：说明你填的 `zwrt_ref` 早于 PR #496 合入（`5ca28be9ca`），清空 `zwrt_ref` 追最新即可。
- `couldn't find remote ref` 报错：`git fetch` 不接受缩写 SHA；留空或用完整 SHA（工作流已能自动展开短 SHA）。
- 联通 PON 注册：XGPON 走 OMCI 直接发 `G7615V2` 型号；EPON 局端若校验短型号才需 `pon.main.onu_model='6152'`。
