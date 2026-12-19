# 交接文档：OnePlus 8 主线内核打包仓库

## 工作区

- 路径：`/home/xe5700/projects/oneplus8-kernel-mainline`
- 当前状态：内核已升级到 **Linux 7.3.9**（`7.3.9-arch1-1-oneplus8+`），打包仓库与内核源码仓库均已推送到 GitHub。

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

### 2. 内核源码仓库（`linux-op8/`）

- 路径：`./linux-op8`
- 远程：`origin` -> `https://github.com/xe5700/archlinux-linux-mainline-oneplus8.git`
- 分支：`master`
- 当前 HEAD：`d6394f864be8aa7095055c3dd235bcc90c2516da`（`docs: README — bump to 7.3.9, drop the 6.19 stanza`）
- 历史结构（**29 个提交，单根、连续**，保留我们自己的全部迭代记录）：
  - 7.2.4 轮（8）：`5281b647a` Linux 7.2.4 baseline → … → `680827b26` update: add license
  - 7.3.6 轮（10）：`c799e3031` Linux 7.3.6 baseline → … → `ae47ada3c` imx471_op8 distinct driver name
  - 7.3.8 轮（11）：`8a00b1561` Linux 7.3.8 baseline → … → `3813b5723` README bump to 7.3.8
  - 7.3.8-3 充电修复：`30bb580af` power: supply: program fast charge current and rerun AICL
  - 7.3.9 轮（12）：`6bf6bad59` Linux 7.3.9 baseline → … → `d6394f864` README bump to 7.3.9
  - 每一轮的 baseline 都只是"上一轮 tip 的子提交"，所以 `git log` 是一条直线、只有一个根。
- 保底引用：
  - 分支 `backup/7.2.4-stack` = `680827b262fb9ee4b7fef6987e6e5ed2066a75fa`，标签 `v7.2.4-op8` = 同一提交
  - 分支 `backup/7.3.6-squash` = `b7c148dd0f4c49df813f9635284f42583f2f2b4c`，标签 `v7.3.6-op8-squashed` = 同一提交
- **历史策略**：保留**本仓库自己的**全部迭代记录（7.2.4 / 7.3.6 / 7.3.8 三轮，29 个提交，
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
- kernelrelease：`7.3.9-arch1` + `-1`(pkgrel) + `-oneplus8`(pkgbase 去掉 linux) → **`7.3.9-arch1-1-oneplus8+`**。
- 包：`linux-oneplus8 7.3.9-1`（49,353,527 B，sha256 `2da560a0…`）、
  `linux-oneplus8-headers 7.3.9-1`（176,642,799 B，sha256 `0960e600…`）。
- 安装脚本：`.build-test/install-739.sh`（OLDVER=7.3.8-arch1-3-oneplus8+，NEWVER=7.3.9-arch1-1-oneplus8+）。
- 充电修复（`30bb580af`）随 7.3.9 原样迁移，未改 AICL 参数。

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
  `localversion.10-pkgrel`（`-1`）和 `localversion.20-pkgname`（`-oneplus8`），
  否则 `package_linux-oneplus8-headers()` 会因 `install: cannot stat 'localversion.*'` 失败（exit 4）。
- 共存版实验包 `linux-oneplus8-736`（写 `/boot/Image-7.3.6`，不碰 `/boot/Image`）
  仍在 `pkgs/` 下，与正式包互不冲突；正式包安装前建议先 `pacman -R linux-oneplus8-736`。
- 注意：`linux-op8` 与 `linux-op8-738` 都被打包仓库 `.gitignore` 忽略；
  在打包仓库中操作 git 不会包含内核源码树。做 `makepkg` 前把 `src/linux-op8`
  软链指向当前要打的那棵树（`--noextract` 依赖这一步）。
