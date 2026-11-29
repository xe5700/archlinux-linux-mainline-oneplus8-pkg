# 交接文档：OnePlus 8 主线内核打包仓库

## 工作区

- 路径：`/home/xe5700/projects/oneplus8-kernel-mainline`
- 当前状态：内核已升级到 **Linux 7.3.6**，打包仓库与内核源码仓库均已推送到 GitHub。

## 仓库概览

### 1. 打包仓库（本目录）

- 远程：`origin` -> `https://github.com/xe5700/archlinux-linux-mainline-oneplus8-pkg.git`
- 分支：`main`
- 关键文件：
  - `PKGBUILD`：Arch Linux 打包脚本，目标包 `linux-oneplus8` / `linux-oneplus8-headers`
  - `config`：内核配置（7.3.6，clang 23 / LLD 23）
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
- 当前 HEAD：`b7c148dd0f4c49df813f9635284f42583f2f2b4c`（`media: i2c: imx471_op8: use a distinct driver name`）
- 历史结构（9 个提交，仍为单根）：
  - `f65000b2a4` Linux 7.3.6 (upstream baseline) ← 无父提交的根
  - `45e486ee88` oneplus8: add OnePlus 8 (instantnoodle) support
  - `1386989751` docs: add README with device support overview and attribution
  - `32bd34ac89` arm64: dts: qcom: pm8150b: add vdd-vbus-supply to typec node
  - `dffc5bdb3b` arm64: dts: qcom: oneplus8: drop variable-voltage sink PDO
  - `80a8b14f1c` arm64: dts: qcom: oneplus8: reserve firmware-owned removed_mem region
  - `1cd2e6725e` power: supply: sysfs: expose charging_enabled
  - `1fc9e29558` update: add license
  - `9fe1495968` docs: README — bump to 7.3.6, acknowledge Xo666/mainline-instantnoodle
  - `b7c148dd0f` media: i2c: imx471_op8: use a distinct driver name
- 保底引用（旧的 7.2.4 历史）：
  - 分支 `backup/7.2.4-stack` = `680827b262fb9ee4b7fef6987e6e5ed2066a75fa`
  - 标签 `v7.2.4-op8` = 同一提交
- 说明：`linux-op8/` 是独立 git 仓库，同时被打包仓库 `.gitignore` 中的 `/linux-op8/` 规则忽略。

## 7.3.6 升级说明

- 基线：`archlinux/linux` 标签 `v7.3.6-arch1`（`bba1a17262fbcd7bbc9c40220391c0765ff09c08`），
  与旧基线 `v7.2.4-arch1`（`e264cadd0786fd7b65e3d1cd67468389e94fd05a`）同一套"去 Arch 化"处理：
  去掉 `EXTRAVERSION = -arch1`、删除 `Documentation/.renames.txt`、
  去掉 `kernel/fork.c` 里的 `unprivileged_userns_clone` 补丁。
- 设备支持层来自 [Xo666/mainline-instantnoodle](https://github.com/Xo666/mainline-instantnoodle)，
  再叠加本仓库自己的修复（见内核仓库 `README.md` 的 "Our fixes" 一节）。
- **`imx471` 冲突**：7.3.6 上游自带一个 `drivers/media/i2c/imx471.c`（Intel ACPI/CCI 驱动，没有
  `of_match_table`，无法绑定任何 DT 节点）。因此本仓库的前摄驱动改名为
  `drivers/media/i2c/imx471_op8.c`，使用独立符号 `CONFIG_VIDEO_IMX471_OP8`，两者可同时编译。
- 配置：`config` 由 `make ARCH=arm64 LLVM=1 olddefconfig` 重新生成，已确认幂等。
  注意旧 7.2.4 配置里 `CONFIG_ARM64_BTI_KERNEL=y`，7.3.6 把它换成 `CONFIG_ARM64_BTI`，
  且在 clang >= 21 时不再允许启用，属预期变化。

## PKGBUILD 关键信息

- `pkgbase=linux-oneplus8`
- `pkgver=7.3.6`，`pkgrel=1`
- `arch=('aarch64')`；本机就是 aarch64，**原生编译**（不是交叉编译）
- 内核源码来源固定到提交：
  - `git+https://github.com/xe5700/archlinux-linux-mainline-oneplus8.git#commit=b7c148dd0f4c49df813f9635284f42583f2f2b4c`
- 实际内核 release 由 `prepare()` 写入的 localversion 决定：
  `7.3.6` + `-1`（pkgrel）+ `-oneplus8`（pkgbase 去掉 `linux`）→ **`7.3.6-1-oneplus8+`**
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

## 后续建议

- 更新内核时：在 `linux-op8` 推送新提交后，同步更新 `PKGBUILD` 的 `#commit=`，
  并 bump `pkgrel`（或 `pkgver`）。
- 改了 `config` 记得更新 `sha256sums`；`grub-oneplus8.fragment`、
  `oneplus8-grub-update`、`90-oneplus8-grub.hook` 目前用 `SKIP`。
- 发布前建议用真正的 `clang`/`lld`/`pahole` 跑一次 `makepkg -A`（本机无 root，
  `makepkg` 的 `package()` 会因无法 chown 失败，只能用 `bsdtar --owner=0 --group=0` 手工打包）。
- 共存版实验包 `linux-oneplus8-736`（写 `/boot/Image-7.3.6`，不碰 `/boot/Image`）
  仍在 `pkgs/` 下，与正式包互不冲突；正式包安装前建议先 `pacman -R linux-oneplus8-736`。
- 注意：`linux-op8` 被打包仓库忽略；在打包仓库中操作 git 不会包含内核源码树。
