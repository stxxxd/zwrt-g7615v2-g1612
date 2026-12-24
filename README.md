# ZWRT 自建编译仓 — ZTE ZXHN G7615V2（联通版 · 光纤接 G1612）

本仓库是 `zlr1/zwrt-g7615v2` 的衍生版，专为**联通 G7615V2（vid=77）**准备，
目标：产出**能通过下行 FTTR 光口对接原厂 G1612 从光猫**的固件。

## 与 zlr1/zwrt-g7615v2 的差异（关键）

| 项 | zlr1（r13） | 本仓库 |
|---|---|---|
| 上游基线 | fxfall/ZWRT next（12-19 前） | fxfall/ZWRT next，**锚定到 `a73ee058fc`（含 PR #496 及后续 FTTR 修复）** |
| FTTR 下行修复 | 叠加 `patches/v2-serdes/`（旧 PR #275 移植，仅改 2 字） | **删除该补丁**，改用官方已合入的 **PR #496**（完整 7 寄存器 1.244G 接收机修复） |
| G1612 光纤对接 | ❌ 会卡 `OMCI timeout` | ✅ #496 让原厂 G1612 可 O5 + OMCI_SYNCED（上游实测 22 分钟在线） |
| 插件 | PassWall/iStore/UPnP/DDNS/DiskMan | 同左（配置原样保留） |

### 为什么删掉 `patches/v2-serdes/`
- zlr1 的补丁移植自已关闭未合并的 PR #275，只改 `trdis=0x2`、`delcfg=0x2fab5983` 两个字，
  实测在 G1612 上仍会在 O5 后卡 `OMCI timeout`。
- 官方 PR #496（commit `5ca28be9ca`）用 notCoder001 从原厂驱动逆出的**完整寄存器集**
  （`0x03004a`/`0x030224=0x3f173019`/`0x030290`/`0x030291`/`0x030225=0x142ca637`/`0x030251[18]`），
  这才是让 G1612 稳定上线的修复，已合入 `next`。
- 保留旧补丁会与新基线的 DTS 属性 / `zx201_pon_gpon_profile_v2` 表冲突，导致 `git apply` 失败。

## 怎么编译（约 10 分钟 + 编译 45~90 分钟）

1. **Fork 本仓库** 到你的 GitHub 账号（或在你的账号下新建仓库上传这些文件）。
2. 仓库 **Actions** → 左侧 `Build ZWRT Firmware` → 右侧 **Run workflow**。
   - `zwrt_ref` 默认 `a73ee058fc781bc52e2872eb00ca7b637c405c75`（含 #496）；想追更新提交可自行填一个更新的 **40 位完整 SHA**（填短 SHA 时工作流会自动调 GitHub API 展开）。
3. 等待 45~90 分钟（首次），去 **Releases** 下载：
   - `zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin`（正式固件，写闪存）
   - `zwrt-zte-zx279133-zte_g7615v2-initramfs.itb`（内存引导 / 首刷 / 救砖）
4. 核对 `sha256sums`。

## 刷机（TTL + TFTP 五步）

与本机联通 G7615V2（V3.0.5P1T3）实测一致的流程，见 `docs/` 与官方文档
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

- 编译失败：进 Actions 看 `Build firmware` 末尾日志；上游 next 迭代快，换一个更新的 `zwrt_ref` 重跑通常可解。
- `#496 not found` 报错：说明你填的 `zwrt_ref` 早于 `5ca28be9ca`，改回默认 `a73ee058fc781bc52e2872eb00ca7b637c405c75` 或更新的提交。
- `couldn't find remote ref` 报错：`git fetch` 不接受缩写 SHA，请填 40 位完整 SHA（当前工作流已能自动展开短 SHA，若仍报错说明 API 解析失败）。
- 联通 PON 注册：XGPON 走 OMCI 直接发 `G7615V2` 型号；EPON 局端若校验短型号才需 `pon.main.onu_model='6152'`。
