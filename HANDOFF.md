# 交接文档：OnePlus 8 主线内核打包仓库

## 工作区

- 路径：`/home/xe5700/projects/oneplus8-kernel-mainline`
- 当前状态：内核 **Linux 7.3.9**（`7.3.9-arch1-1-oneplus8+`）**已安装并正在本机运行**
  （本次 boot 起于 2026-12-25 00:29:52）。本轮 SMB5 充电驱动重写与 DTS 改动**已提交到内核树
  `round739`**（`9810215b8`、`4185945db`），但**尚未推送远端**；`PKGBUILD` 的 `pkgrel` 已 bump 到 2、
  `#commit=` 已同步（工作区未提交）。细节见下面「⚠️ 下一会话请先看这里」一节。

## ⚠️ 下一会话请先看这里（2026-12-25 交接）

### 已完成并已在硬件上生效

1. **SMB5 充电驱动重写**：`linux-op8-738/drivers/power/supply/qcom_pm8150b_charger.c`
   （+582/−187，已提交 `9810215b8`，分支 `round739`；两项改动合计 +588/−188）。
2. **DTS**：`sm8250-oneplus-instantnoodle.dts` 里 `charger@66`（`compatible = "ti,bq25980"`）
   改为 `status = "disabled"`（已提交 `4185945db`）—— 它是 2S（7.0–9.54V 输入）电荷泵，本板是单电芯 + 5V/6A warp 路径，
   保留只会 probe 失败（`-110`）。重启后 `dmesg | grep -i bq25980` 已无任何输出。
3. **构建通过**：`bash .build-test/build739/run.sh > .build-test/build739/build2.log`
   → `MAKE_EXIT=0`、**0 warning**、kernelrelease `7.3.9-arch1-1-oneplus8+`。
4. **重新打包，覆盖了同名旧包**（旧 `7.3.9-1` 是 12-19 打的、**不含**本轮驱动改动）：
   - `linux-oneplus8-7.3.9-1-aarch64.pkg.tar.zst` 49,362,361 B，
     sha256 `8352bd09a94b3def141fc7f1e998daa200a1b2151c033cefd2dfbef6c20fac00`
   - `linux-oneplus8-headers-7.3.9-1-aarch64.pkg.tar.zst` 176,650,432 B，
     sha256 `5b303f6bdf7087fec7429b00cd89cca5f2ec52de3f67279f8266cd3351e5f2c6`
   - 以上为 2026-12-25 实测值，与磁盘实际文件一致；本文「7.3.9 升级说明」与
     `.build-test/INSTALL-7.3.9-1.md` 已同步（旧记录 `2da560a0…` / `0960e600…` 已失效，不要再核对）。
5. **安装**：`sudo bash .build-test/install-739.sh`（内含 OLDVER 断言 `7.3.8-arch1-3-oneplus8+`）成功。
   - `pacman -Q linux-oneplus8` → `7.3.9-1`；`/boot/Image` sha256
     `0e5ac7b4580ffe8805967b4897a5038c80ae23b5bc1d0551a4a9c132b34e855d`，
     与工作树 `linux-op8-738/arch/arm64/boot/Image` **逐字节一致**；
     `strings /boot/Image | grep -c tcpm-source-psy` = 1（确认含新驱动）。
   - 回退通道齐全：`/boot/Image-7.3.8-arch1-3-oneplus8+`、
     `/boot/dtbs-7.3.8-arch1-3-oneplus8+/qcom/sm8250-oneplus-instantnoodle.dtb`、
     `/var/backups/op8-kernel-7.3.8-arch1-3-oneplus8+/modules`（582 个 `.ko`，
     已还原到 `/usr/lib/modules/7.3.8-arch1-3-oneplus8+`）。
   - `/boot/grub/custom.cfg` 现有 4 条 fallback：`7.3.6` / `7.2.4 (rescue)` /
     `7.3.8-arch1-2` / `7.3.8-arch1-3`。
   - `/etc/default/grub`：`GRUB_TIMEOUT=20`、`GRUB_TIMEOUT_STYLE=menu`、`GRUB_DEFAULT=saved`。
6. **重启后实测（充电中）**：
   - `dmesg`：`qcom-pm8150b-charger c440000.spmi:pmic@2:charger@1000:
     charge limits: float=4430000 uV fast=1500000 uA input=500000 uA`；无 `failed to set input current`。
   - `pm8150b-charger`：`online=1`、`current_max=1600000`（读 AICL 结果）、
     `current_now≈1.387 A`、`voltage_now≈4.578 V`、
     `usb_type=Unknown SDP [DCP] CDP`；`status` 在 `Charging` / `Not charging` 间交替 ——
     这是 `battery-limiter.service` 每 10s 写 `charging_enabled` 造成的，**不是驱动问题**。
   - `tcpm-source-psy-c440000.spmi:pmic@2:typec@1500`：`online=1`、`current_max=3000000`、
     `voltage_now=5000000`、`usb_type=C PD [PD_PPS] PD_SPR_AVS PD_PPS_SPR_AVS`。
   - `bq27411-0`：`capacity=84`、`voltage_now` 4.11–4.26 V、`current_now` 0.2–0.66 A（真在进电）。

### 待办 / 已知缺口

1. **驱动改动已提交，但尚未推送远端**：内核树 `linux-op8-738`（分支 `round739`）HEAD 已是
   `4185945dbe2b88a5d4242882bef6f258e351a9ad`，含 `9810215b8`（充电驱动 +582/−187）与
   `4185945db`（DTS +6/−1）两个提交；`git status` 只剩未跟踪的构建产物
   `localversion.10-pkgrel` / `localversion.20-pkgname` / `version`。
   **打包前必须先 push**：`origin/master` 仍停在 `d6394f864`，`4185945db` 远端不存在，
   否则不带 `--noextract` 的 makepkg 会拉不到 pin 的提交。
   `push origin round739:master` 是 fast-forward（`d6394f864` 是 `4185945db` 的祖先），
   不需要 force；本地 `master` 分支停在 `30bb580af`，落后于 `origin/master`，不要拿它当基准。
2. **`current_max` 读到 1.6 A 而非 TCPM 协商的 3 A**：`battery-limiter` 只写 `charging_enabled`、
   不写 `current_max`，所以 1.6 A 是 AICL 收敛结果（适配器/线材能力）。要确认
   `smb5_status_change_work` 的 TCPM 分支确实生效，可手动验证：
   `echo 3000000 | sudo tee /sys/class/power_supply/pm8150b-charger/current_max`
   （会走 `smb5_set_icl_current(chip, 3000000, false)`）。日志里没有
   `failed to set input current`，说明驱动侧设置没报错。
3. **寄存器无法直接核对**：`/sys/kernel/debug/regmap/0-02/registers` 65536 行全部返回 `XX`（不可读），
   只能靠 sysfs + dmesg 验证。
4. **headers 包未同步**：`pacman -Q linux-oneplus8-headers` 仍是 **7.3.6-1**（旧）。
   新 headers 7.3.9-1 包已构建但**没装**；需要编译 DKMS/外部模块时执行
   `sudo pacman -U linux-oneplus8-headers-7.3.9-1-aarch64.pkg.tar.zst`。
5. **有意没做的移植**（先跑通再定）：未加 `qcom_smbx.c` `smb_init_seq` 里的 `CHGR_CFG2`
   （软件控制充电使能）、`STAT_CFG`、`PRE_CHARGE_CURRENT_CFG`（0.5 A）、AICL 阈值（0x3）。
   注意本驱动 `qcom_pm8150b_charger.c:63-69` 的 `CHGR_CFG2` 是 **PM8150B 自己的位布局**
   （`EN_FAVOR_IN_BIT BIT5`、`SOC_BASED_RECHG_BIT BIT1`），**但未经 vendor 证实、且当前代码未使用**：
   OP8 vendor `smb5-reg.h:79-83` 找不到 `EN_FAVOR_IN_BIT`，且 `SOC_BASED_RECHG_BIT` 是
   `GENMASK(2,1)`（两位 mask）；**不能照抄 smbx 的** `CHG_EN_SRC BIT7 / CHG_EN_POLARITY BIT6` 掩码，
   移植前须先对照 vendor 核实位布局。
6. **异常重启诊断（用户 2026-12-24 提出）结论**：无内核 panic / oops，`pstore`（ramoops
   `@0xb0000000`）为空，journal 在 2026-12-24 00:56:28 骤然截断、无 shutdown 记录
   → 倾向**硬件/电源侧瞬断或 PMIC 保护**，不是内核崩溃。旁证：电池老化
   （`battery-limiter` 报健康度 **60%**；`charge_full=2,554,000 µAh` vs
   `charge_full_design=4,270,000 µAh`），limiter 在 4.24 V / 4.10 V 间每 10s 切换，
   电压跳变剧烈（4.25 V → 4.02 V）。建议：换电池后停用 limiter 观察。
   当前 boot 已稳定运行 50 分钟以上。
7. **代码疑点（t1 核实，已确认代码错）**：`smb5_handle_wdog_bark()` 在
   `qcom_pm8150b_charger.c:1041` 的 `regmap_write(chip->regmap, BARK_BITE_WDOG_PET, …)`
   **漏加 `chip->base`**（全文件其余 20 余处 regmap 访问均加了），实际写 `0x643` 而非
   `0x1643`。当前因 `init_seq` 已关看门狗（`:1200-1203`）不会触发，属「代码错但不发作」。
8. **`smb5_get_prop_status(:448-503)` 的 `INHIBIT_CHARGE=0`** 被外层 mask 截成 `UNKNOWN`
   （vendor 映射为 `FULL`）。
9. **待确认项**（t1 列出、尚未逐一核实，勿当已确认缺陷）：SDP 分支未写
   `CMD_ICL_OVERRIDE`、HC 后 AICL rerun 条件与 vendor 不同、`set_property CURRENT_MAX`
   固定 `sdp_mode=false`、无 `.suspend`/`.resume`（`dev_pm_set_wake_irq` 在 `:1395` 但
   未 `device_init_wakeup`）、`:1350-1351` 与 `:1363-1364` 重复 `drv_data`/`fwnode` 赋值。
10. **打包仓库 3 个未跟踪目录**：`.patches-rescued/` 与 `patches/`（同一个
    `venus-opp-fix.patch`，对 `linux-op8-738` 可干净 apply，当前 venus 节点是 `disabled`）、
    `android-src/`（222 MB 仅 `.git`，与打包无关）。三者都未被 `.gitignore` 覆盖，有误提交
    风险；建议后续在 `.gitignore` 中显式忽略（此处只记建议，不改 `.gitignore`）。

### 关键实现要点（读代码时的地图）

驱动 `linux-op8-738/drivers/power/supply/qcom_pm8150b_charger.c`（1437 行）：

- **未采用 vendor 的 `CMD_ICL_OVERRIDE`，改为写 `USBIN_LOAD_CFG` bit4**：OP8 vendor
  `smb5-reg.h:267-268` 确实定义了 `CMD_ICL_OVERRIDE_REG (USBIN_BASE+0x42)` /
  `ICL_OVERRIDE_BIT BIT(0)`，vendor `smb5-lib.c:155-199` 的 `smblib_icl_override` 会按模式
  写它；本驱动删掉该宏后，`smb5_icl_override(:543)` 只写 `USBIN_LOAD_CFG.BIT4`，且没有
  清/设 `CMD_ICL_OVERRIDE`。与 vendor 时序的等价性**待核**。
- ICL 设置走 `smb5_set_icl_current(chip, icl_ua, sdp_mode)`（:592），按 vendor
  `smblib_set_icl_current` 时序：≤25 mA → suspend；SDP 离散值（100/150/500/900 mA）→
  `smb5_set_sdp_current()` 写 `USBIN_ICL_OPTIONS` bit2:1 且 `hc_mode=false`；其余 → 先降到
  SDP 100 mA、写 `USBIN_CURRENT_LIMIT_CFG`（`0x370`）、`hc_mode=true`；然后写
  `USBIN_MODE_CHG_BIT=hc_mode`、`smb5_icl_override(hc_mode)`（`USBIN_LOAD_CFG 0x365` bit4）、
  最后 unsuspend。
- `smb5_status_change_work()`（:754）：先查 `USBIN_INT_RT_STS` bit4，不在位就 suspend；
  有 TCPM 就读 `ONLINE`/`CURRENT_MAX` —— **离线或 0 mA 时保持输入挂起**（PD 合同前
  `port->current_limit=0`，qcom tcpc 没有 `get_current_limit` 回调），协商成功后按 50 mA
  向下取整；无 TCPM 则最多 5 次 1s 重扫，并退到 APSD 兜底（CDP/DCP 1.5 A、SDP 500 mA）；
  非 SDP 才 `smb5_run_aicl()`。
- TCPM 接入：`smb5_psy_changed()`（:727）只认 `PSY_EVENT_PROP_CHANGED` + 前缀
  `TCPM_PSY_PREFIX "tcpm-source-psy-"`，缓存名字后 `schedule_delayed_work`；
  `smb5_tcpm_match()`（:669）用 `power_supply_for_each_psy` 首次扫描。
- 浮充电压编码**用 SMB5 的**：`SMB5_FLOAT_VOLTAGE_MIN_UV 3600000` + `STEP 10000`
  （4.435 V → sel 83）。注意实际按 10 mV 步进**向下取整**到 4.430 V（dmesg 实测
  `float=4430000 uV`）。旧 7.3.8 内核里那段
  `(voltage_max_design_uv - 3487500) / 7500 + 1` 是 **SMB2** 公式，对 PM8150B 是错的。
- `smb5_power_supply_init()`（:1066）：从 battery DTS 取 `voltage-max-design-microvolt=4435000`、
  `constant-charge-current-max-microamp=1500000`，写 `FLOAT_VOLTAGE_CFG(0x70)` /
  `FAST_CHARGE_CURRENT_CFG(0x61)`，再 `smb5_set_icl_current(SDP 500 mA, true)` 并使能充电。
- `smb5_init_seq`（**8 项**，:1185-1216）：`TYPE_C_CFG`（BC1P2_START_ON_CC=0）、
  `USBIN_OPTIONS_1_CFG`（保留 BC1P2_SRC_DETECT，关 HVDCP）、
  `USBIN_ICL_OPTIONS`（USBIN_MODE_CHG=1）、
  `USBIN_LOAD_CFG`（ICL_OVERRIDE_AFTER_APSD=0）、`SNARL_BARK_BITE_WD_CFG`（→0）、
  `WD_CFG`（关看门狗）、`USBIN_AICL_OPTIONS_CFG`（PERIODIC_RERUN|EN|SUSPEND_ON_COLLAPSE）、
  `AICL_RERUN_TIME_CFG`（12s）。
- `smb5_probe()`（:1280）：先记下 `initial_usb_suspend` / `initial_charge_enable` 并挂
  `devm_add_action_or_reset(smb5_restore_charge_state)` → 挂起输入 + 禁充 → `smb5_init_hw()`
  → 注册 psy（名字 `%s-charger`）→ `devm_delayed_work_autocancel(status_change_work)`
  → 4 个 IRQ（bat-ov / usbin-plugin / usbin-icl-change / wdog-bark）
  → `dev_pm_set_wake_irq` → 注册 psy notifier → 摘掉 restore 动作 → 调度 work。

## 仓库概览

### 1. 打包仓库（本目录）

- 远程：`origin` -> `https://github.com/xe5700/archlinux-linux-mainline-oneplus8-pkg.git`
- 分支：`main`
- 关键文件：
  - `PKGBUILD`：Arch Linux 打包脚本，目标包 `linux-oneplus8` / `linux-oneplus8-headers`
  - `config`：内核配置（7.3.9，clang 23 / LLD 23）
  - `linux-oneplus8.install`：安装钩子
  - `linux.preset`：mkinitcpio preset 模板
  - `grub-oneplus8.fragment`：GRUB 片段模板 → 安装为 `/etc/grub.d/09_oneplus8`
  - `oneplus8-grub-update`：生成的辅助脚本 → `/usr/bin/oneplus8-grub-update`
  - `90-oneplus8-grub.hook`：pacman hook → 自动重跑 `grub-mkconfig`
  - `makepkg-aarch64.conf`：aarch64 makepkg 配置
  - `.gitignore`：忽略构建产物、源码压缩包、`/linux-op8/` 等本地构建/源码目录

### 2. 内核源码仓库（`linux-op8-738/`）

- 路径：`./linux-op8-738`（打包仓库 `src/linux-op8` 软链指向它；原 `./linux-op8` 已不存在）
- 远程：`origin` -> `https://github.com/xe5700/archlinux-linux-mainline-oneplus8.git`
- 分支：`round739`（HEAD `4185945db`，尚未推送；`origin/master` 仍为 `d6394f864`）
- 当前 HEAD：`4185945dbe2b88a5d4242882bef6f258e351a9ad`（`arm64: dts: qcom: sm8250-oneplus-instantnoodle: disable bq25980 charger`）
- 历史结构（**47 个提交，单根、连续**，保留我们自己的全部迭代记录）：
  - 7.2.4 轮（8）：`5281b647a` Linux 7.2.4 baseline → … → `680827b26` update: add license
  - 7.3.6 轮（10）：`c799e3031` Linux 7.3.6 baseline → … → `ae47ada3c` imx471_op8 distinct driver name
  - 7.3.8 轮（11）：`8a00b1561` Linux 7.3.8 baseline → … → `3813b5723` README bump to 7.3.8
  - 7.3.8-3 充电修复：`30bb580af` power: supply: program fast charge current and rerun AICL
  - 7.3.9 轮（14）：`6bf6bad59` Linux 7.3.9 baseline → … → `d6394f864` README bump to 7.3.9
    → `9810215b8` charger vendor ICL timing and TCPM support
    → `4185945db` dts disable bq25980 charger
  - 每一轮的 baseline 都只是"上一轮 tip 的子提交"，所以 `git log` 是一条直线、只有一个根。
- 保底引用：
  - 分支 `backup/7.2.4-stack` = `680827b262fb9ee4b7fef6987e6e5ed2066a75fa`，标签 `v7.2.4-op8` = 同一提交
  - 分支 `backup/7.3.6-squash` = `b7c148dd0f4c49df813f9635284f42583f2f2b4c`，标签 `v7.3.6-op8-squashed` = 同一提交
- **历史策略**：保留**本仓库自己的**全部迭代记录（7.2.4 / 7.3.6 / 7.3.8 / 7.3.9 四轮，47 个提交，
  单根连续），每轮 baseline 都是上一轮 tip 的子提交。Arch 官方那 2000 条上游提交不入库：
  浅克隆仓库无法推送到非浅远端（`shallow update not allowed`），全量 unshallow 要 6.7 GB；
  上游内容通过 baseline 提交的 tree 逐字节保证（7.3.8 基线与 `v7.3.8-arch1` tree 哈希相同）。
- 说明：`linux-op8/` 是独立 git 仓库，同时被打包仓库 `.gitignore` 中的 `/linux-op8/` 规则忽略。

## 7.3.9 升级说明

- 基线：`archlinux/linux` 标签 `v7.3.9-arch1`（`66bdd6483eb1828fbe3f16bddd73a49a9ec5e1c0`），
  基线提交 `6bf6bad59` 的 tree 与之逐字节一致（`ab74ef2d4db73ce5e6a8a02172497b82d77478a0`）。
- 上游 7.3.8→7.3.9：514 个提交、503 个文件、+6634/−2562；与 12 个设备层提交涉及的文件**无重叠**，
  cherry-pick 零冲突，设备层文件与 7.3.8 树逐字节相同。
- `config` 相对 7.3.8 只多 4 行（版本注释 + olddefconfig 补的 6 个 `..._is_not_set` 行；
  `CONFIG_OPLUS_TRIKEY_*`、`CONFIG_IST_UP`、`CONFIG_MXM_*` 等）。
- kernelrelease：`7.3.9-arch1` + `-1`(pkgrel) + `-oneplus8`(pkgbase 去掉 linux) → **`7.3.9-arch1-1-oneplus8+`**
  （12-25 重打包后仍是这个 release；下一次 `pkgrel=2` 打包将变成 `7.3.9-arch1-2-oneplus8+`）。
- 包（2026-12-25 重打包后实际磁盘文件，sha256 已实测）：
  `linux-oneplus8 7.3.9-1`（49,362,361 B，sha256 `8352bd09a94b3def141fc7f1e998daa200a1b2151c033cefd2dfbef6c20fac00`）、
  `linux-oneplus8-headers 7.3.9-1`（176,650,432 B，sha256 `5b303f6bdf7087fec7429b00cd89cca5f2ec52de3f67279f8266cd3351e5f2c6`）。
  旧记录（49,353,527 B/`2da560a0…`、176,642,799 B/`0960e600…`）是被覆盖掉的旧包，已作废。
- 安装脚本：`.build-test/install-739.sh`（OLDVER=7.3.8-3-oneplus8+，NEWVER=7.3.9-1-oneplus8+）。
  ⚠️ 该脚本仍把包名与 NEWVER 写死为 7.3.9-1；下次 `pkgrel=2` 打包后须同步 OLDVER/NEWVER 与包名。
- 充电修复（`30bb580af`）随 7.3.9 原样迁移，未改 AICL 参数；12-25 的两条提交（`9810215b8`、`4185945db`）另见上文。

## 7.3.8 升级说明

- 基线：`archlinux/linux` 标签 `v7.3.8-arch1`（`2eb56d2900bf514f44946ccc8dbf5179fce94fee`）。
- **Arch 补丁完整保留**：7.3.8 基线就是上游树本身，与 `v7.3.8-arch1` 的 tree 哈希
  完全相同（`6c7fa89fe3522bb417283b438147e144f0549ac3`），
  `EXTRAVERSION = -arch1`、`kernel/fork.c` 的 `unprivileged_userns_clone`、
  `Documentation/.renames.txt` 一个都没动。
  （旧的 7.3.6 树恰恰相反——当年做过"去 Arch 化"，删了那 25 行 userns 补丁、
  清空了 `EXTRAVERSION`；本轮升级已经把这笔账还上。）
  代价是 kernelrelease 里带 `-arch1`：

  `7.3.8-arch1` + `-1`(pkgrel) + `-oneplus8`(pkgbase 去掉 linux) → **`7.3.8-arch1-1-oneplus8+`**
- 7.3.6 → 7.3.8 上游改动：1476 文件、+25001/-9731；本仓库补丁涉及的文件在其中**全部未变**，
  因此 9 个补丁可无冲突叠加。
- 设备支持层来自 [Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle)，
  再叠加本仓库自己的修复（见内核仓库 `README.md` 的 "Our fixes" 一节）。
- **`imx471` 冲突**：7.3.x 上游自带一个 `drivers/media/i2c/imx471.c`（Intel ACPI/CCI 驱动，没有
  `of_match_table`，无法绑定任何 DT 节点）。因此本仓库的前摄驱动改名为
  `drivers/media/i2c/imx471_op8.c`，使用独立符号 `CONFIG_VIDEO_IMX471_OP8`，两者可同时编译。
- 配置：`config` 由 `make ARCH=arm64 LLVM=1 olddefconfig` 重新生成，已确认幂等。
  注意旧 7.2.4 配置里 `CONFIG_ARM64_BTI_KERNEL=y`，7.3.6 把它换成 `CONFIG_ARM64_BTI`，
  且在 clang >= 21 时不再允许启用，属预期变化。

## PKGBUILD 关键信息

> 2026-12-25 核对后的实际值（工作区改动，尚未在打包仓库提交）：
> `pkgbase=linux-oneplus8`、`pkgver=7.3.9`、`pkgrel=2`（原 1）、
> `source=("linux-op8::git+https://github.com/xe5700/archlinux-linux-mainline-oneplus8.git#commit=4185945dbe2b88a5d4242882bef6f258e351a9ad")`、
> `sha256sums=('SKIP'...)`。
> `#commit=` 已同步到内核树 `round739` 当前 HEAD `4185945db`（含 `9810215b8` 充电驱动 + `4185945db` DTS）。
> `config` / `linux.preset` 的 sha256 未变，与 `sha256sums` 一致。
> ⚠️ `4185945db` **尚未推送到 origin**；打包前须先 `git -C linux-op8-738 push origin round739:master`（fast-forward）。
> 另：`src/linux-op8` 是指向 `linux-op8-738` 的软链，不带 `--noextract` 的 makepkg 建议先移除软链另做全新克隆，避免 detach 工作树；`src/config` 是旧版（`a224df8a…`），根目录 `config` 才是当前版。

- `pkgbase=linux-oneplus8`
- `pkgver=7.3.8`，`pkgrel=1`
- `arch=('aarch64')`；本机就是 aarch64，**原生编译**（不是交叉编译）
- 内核源码来源固定到提交：
  - `git+https://github.com/xe5700/archlinux-linux-mainline-oneplus8.git#commit=468952f136657b0e12918260093aafcfe5c8817c`
- 实际内核 release 由 `prepare()` 写入的 localversion 决定：
  `7.3.8-arch1` + `-1`（pkgrel）+ `-oneplus8`（pkgbase 去掉 `linux`）→ **`7.3.8-arch1-1-oneplus8+`**
- 构建工具链：`clang` / `lld` / `llvm` / `pahole`（BTF 需要）。本机没有 root，
  已把包解压到 `.build-test/tc/usr` 使用：
  ```
  P=/home/xe5700/projects/oneplus8-kernel-mainline/.build-test/tc/usr
  export PATH=$P/bin:$PATH LD_LIBRARY_PATH=$P/lib
  ```
  手工构建命令：
  ```
  cd linux-op8
  make ARCH=arm64 LLVM=1 -j6 Image Image.gz modules dtbs
  ```

## GRUB 集成（本次新增）

板子必须显式传 device tree：固件自带的 DTB 缺少 firmware-owned `0x80b00000` 预留，
内核第一次写那段地址就会静默重启。而 stock `grub-mkconfig` 根本不会生成 `devicetree` 行。

做法（不再手改 `/etc/grub.d/10_linux` 和 `/etc/default/grub`）：

- 包安装 `/etc/grub.d/09_oneplus8`。以 `09_` 开头 → 排在 `10_linux` 之前 → 成为菜单第一项；
  配置是 `GRUB_DEFAULT=saved` 且 `grubenv` 里没有 `saved_entry`，所以默认就启动它。
- `root=` **必须**写成设备节点（`root=/dev/sda23`）或 `PARTUUID=`，**绝不能写 `UUID=`**。
  内核对 `root=UUID=` 完全没有解析器（`block/early-lookup.c` 只认 `PARTUUID=`、`PARTLABEL=`、
  `/dev/…`），解析失败后 `ROOT_DEV` 为 0，`mount_root()` 会拿 `unknown-block(0,0)` 逐个文件系统试挂，
  最后 `panic("VFS: Unable to mount root fs")`。教训来自第一版包：照抄 `10_linux` 的 `UUID=` 写法
  导致无法启动（屏幕上那串 `ext3/ext4/f2fs: Unknown parameter 'subvol'` 只是多文件系统重试的正常噪声）。
  片段现在的顺序是 `/dev/sda23` → `PARTUUID=` → 硬编码设备路径。
- 换机型/换 DTB：在 `/etc/default/grub.d/90-oneplus8.cfg` 里写
  `ONEPLUS8_DTB="sm8250-oneplus-instantnoodlep.dtb"`（8 Pro）。
- `90-oneplus8-grub.hook` 在安装/升级/卸载后自动跑 `grub-mkconfig`；
  `oneplus8-grub-update` 失败也不会让 pacman 事务失败。

## 已执行操作

### 7.3.9 这一轮（2026-12-19）

1. 先把 7.3.8-3 已发布的两处充电改动提交为 `30bb580af`（`power: supply: program fast charge current and rerun AICL`），
   打 `v7.3.8-3-op8` 标签与 `backup/7.3.8-round` 分支保底。
2. `git fetch --depth=600` 取 `v7.3.9-arch1`；用 `git commit-tree`（父 = 30bb580af）建 7.3.9 基线 `6bf6bad59`，
   tree 与上游 tag 逐字节相同。
3. 12 个设备层提交（`8a00b1561..backup/7.3.8-round`）`git cherry-pick -x --stdin` 零冲突迁移。
4. README 改成 7.3.9（`d6394f864`）；`olddefconfig` 重生成 config（只差版本注释 + 6 个 not-set 行）。
5. 完整构建（`.build-test/build739/run.sh`）：`Image` 49,885,696 B、`Image.gz` 16,720,680 B、
   582 个 `.ko`、两个板级 DTB；0 error。kernelrelease `7.3.9-arch1-1-oneplus8+`。
6. `makepkg --noextract --nodeps -f` 出包 7.3.9-1，包内 `boot/Image` 与源码树逐字节一致。
7. 推送内核仓库 `round739` → `origin/master`（fast-forward `83a1186a4..d6394f864`）。
8. 打包仓库 `PKGBUILD` pkgver=7.3.9 / pkgrel=1 / commit=d6394f864 / config sha256 已更新。

### 7.3.9 第二轮：充电驱动重写提交与 PKGBUILD 同步（2026-12-25）

1. 提交内核树两个目标文件（`linux-op8-738`，分支 `round739`）：
   - `9810215b8` `power: supply: qcom_pm8150b_charger: vendor ICL timing and TCPM support`（+582/−187）
   - `4185945db` `arm64: dts: qcom: sm8250-oneplus-instantnoodle: disable bq25980 charger`（+6/−1）
   合计与初始工作树 diff +588/−188 一致；未混入 `localversion.*` / `version`。
2. 审查（t6）通过：提交信息与代码一致、DTS 节点已 disabled、`bash -n PKGBUILD` 通过、
   config/linux.preset 哈希未变；未 push、未覆盖 7.3.9-1 包、未改 `/boot` 与 GRUB。
3. 同步 `PKGBUILD`（工作区改动，未提交）：`pkgrel` 1→2，`#commit=` 改为
   `4185945dbe2b88a5d4242882bef6f258e351a9ad`。
4. 本文件与 `.build-test/INSTALL-7.3.9-1.md` 按实测哈希与核实后的事实更新（t7）。
5. 尚未做：`git push origin round739:master`（fast-forward）；下一次 pkgrel=2 打包与安装；headers 7.3.9-1 安装。

### 7.3.8 这一轮（2026-12-07）

1. 用 `gitbare/linux-7.3.6-arch` 这个 7.3.6 浅边界仓库增量取 `v7.3.8-arch1`
   （`fetch --depth=2000`，只多占 316 MB），得到 2000 条真实上游提交。
2. 从边界仓库 clone 出 `linux-op8-738`，把 9 个 OnePlus 补丁 cherry-pick 到
   `v7.3.8-arch1` 上，**零冲突**（上游 7.3.6→7.3.8 未触及这些文件）。
3. 生成 7.3.8 的 `config`：与 7.3.6 仅差版本注释、2 个新 erratum、
   `CONFIG_PHY_GOOGLE_USB` 消失；幂等已验证。
4. 完整构建：`Image` 49,820,160 B（sha256 `5be217ad…`）、`Image.gz` 16,714,750 B、
   `vmlinux` 384,825,720 B、582 个 `.ko`、两个板级 DTB；0 error / 0 warning。
   kernelrelease = `7.3.8-arch1-1-oneplus8+`。
5. 放弃真实历史、改回 squash-root（浅克隆无法推送），force-with-lease 覆盖 `master`
   到 `468952f136657b0e12918260093aafcfe5c8817c`；旧 tip 保底为
   `backup/7.3.6-squash` / `v7.3.6-op8-squashed`。
6. `makepkg --noextract --nodeps -f` 出包：`linux-oneplus8 7.3.8-1`
   （49,334,745 B，sha256 `c4eb631b…`）与 `linux-oneplus8-headers 7.3.8-1`
   （176,611,553 B）；包内 `boot/Image` 与源码树逐字节一致。

### 7.3.6 那一轮

1. 克隆打包仓库与内核源码仓库；确认两边 clean 且 PKGBUILD pin 与 HEAD 一致。
2. 从 `archlinux/linux` 取 `v7.2.4-arch1` / `v7.3.6-arch1` 两个标签做对比，确认旧基线
   只是"上游 7.2.4 去掉 Arch 补丁"。
3. 以 `v7.3.6-arch1` 为基础重建 7.3.6 根提交，逐个 cherry-pick 原 7 个提交，解决
   `imx471` 冲突（改名为 `imx471_op8.c`）。
4. 重写 `README.md`：版本改 7.3.6，新增 Xo666 仓库鸣谢、"Our fixes" 与 `imx471` 说明。
5. 重新生成 `config` 并验证幂等；完整构建通过（0 error / 0 warning），
   `Image` 49,820,160 B，`vmlinux` 384,537,488 B，两个板级 DTB 均生成。
6. 推送内核仓库：先推 `v7.2.4-op8` 标签与 `backup/7.2.4-stack` 分支保住旧历史，
   再 force-with-lease 覆盖 `master`。
7. 打包仓库 `origin` 与内核仓库 `origin` 均改为 `https://github.com/...`（加速地址不支持上传）。
8. 修掉两个真实缺陷：GRUB 片段发出 `root=UUID=`（内核根本没有 UUID= 解析器，
   导致 `VFS: Unable to mount root fs` panic）、`imx471_op8` 与上游 `imx471`
   驱动同名（`already registered, aborting`，前摄不 probe）。
9. 再修 `savedefault` 守卫：`save_default_entry` 是 shell **函数**不是变量，
   `${save_default_entry:-}` 恒为空，导致第一个菜单项从不写 `savedefault`。

## 后续建议

- 更新内核时：在 `linux-op8` 推送新提交后，同步更新 `PKGBUILD` 的 `#commit=`，
  并 bump `pkgrel`（或 `pkgver`）。
- 改了 `config` 记得更新 `sha256sums`；`grub-oneplus8.fragment`、
  `oneplus8-grub-update`、`90-oneplus8-grub.hook` 目前用 `SKIP`。
- **`makepkg` 在本机是可以用的**（裸机跑 `makepkg` 会报 "Running makepkg as root is not allowed"，
  但普通用户 + fakeroot 正常，`bsdtar -tvf` 里所有者是 `0 root root`）。之前以为不行，
  是因为大量 `cp -a` 保留属主的复制会踩 fakeroot；从空目录建包没问题。
- 用 `--noextract` 时 **`prepare()` 会被整个跳过**！必须在调用前手工写好
  `localversion.10-pkgrel`（2026-12-25 的 `pkgrel=2` 对应 `-2`，此前为 `-1`）和
  `localversion.20-pkgname`（`-oneplus8`），
  否则 `package_linux-oneplus8-headers()` 会因 `install: cannot stat 'localversion.*'` 失败（exit 4）。
- 共存版实验包 `linux-oneplus8-736`（写 `/boot/Image-7.3.6`，不碰 `/boot/Image`）
  仍在 `pkgs/` 下，与正式包互不冲突；正式包安装前建议先 `pacman -R linux-oneplus8-736`。
- 注意：`linux-op8` 与 `linux-op8-738` 都被打包仓库 `.gitignore` 忽略；
  在打包仓库中操作 git 不会包含内核源码树。做 `makepkg` 前把 `src/linux-op8`
  软链指向当前要打的那棵树（`--noextract` 依赖这一步）。
