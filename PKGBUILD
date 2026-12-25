# Maintainer: xe5700 <xe5700@outlook.com>
# OnePlus 8 (instantnoodle / instantnoodlep) mainline kernel for aarch64
#
# 这是 **bin** 版：不编译内核，直接下载本项目 GitHub Release 上的预编译包，
# 解包后重新封装成 pacman 包。适合没有交叉编译环境、或不想等 20 分钟编译的用户。
#
#   安装 bin 版：   makepkg -si
#   源码版（main）：makepkg -A   （x86_64 主机交叉编译）
#
# 预编译包由 main 分支的 PKGBUILD 构建，版本号必须与下面的 _rel 一致。

pkgbase=linux-oneplus8
_desc="OnePlus 8 (instantnoodle) mainline kernel"
pkgver=7.3.9
pkgrel=1

# Release tag 与资产名。升级版本时同步改这四行和 sha256sums。
_rel="v${pkgver}-${pkgrel}"
_baseurl="https://github.com/xe5700/archlinux-linux-mainline-oneplus8-pkg/releases/download/${_rel}"
_kernpkg="linux-oneplus8-${pkgver}-${pkgrel}-aarch64.pkg.tar.zst"
_hdrmpkg="linux-oneplus8-headers-${pkgver}-${pkgrel}-aarch64.pkg.tar.zst"

arch=('aarch64')
url="https://github.com/xe5700/archlinux-linux-mainline-oneplus8"
license=('GPL-2.0-only')
options=('!strip')
# bin 版不需要编译工具链；libarchive(bsdtar) 属于 base。
makedepends=()

source=("kernel-pkg::${_baseurl}/${_kernpkg}"
        "headers-pkg::${_baseurl}/${_hdrmpkg}"
        'linux-oneplus8.install')
sha256sums=('8352bd09a94b3def141fc7f1e998daa200a1b2151c033cefd2dfbef6c20fac00'
            '5b303f6bdf7087fec7429b00cd89cca5f2ec52de3f67279f8266cd3351e5f2c6'
            'SKIP')

# 从预编译包里解出文件树，丢掉 pacman 自己的元数据文件。
# 符号链接（headers 包里有很多）由 bsdtar 原样保留。
_extract_pkg() {
  local src="$1" dest="$2"
  # --no-same-owner: 预编译包里的属主是 root，普通用户解包时 chown 会失败。
  # 真正的属主由 makepkg 的 fakeroot 在打包阶段记录。
  bsdtar -x -o -f "$src" -C "$dest" \
    --exclude='.PKGINFO' \
    --exclude='.MTREE' \
    --exclude='.BUILDINFO' \
    --exclude='.INSTALL'
}

# 内核模块目录名即 kernelrelease（例：7.3.9-arch1-1-oneplus8+）。
_kernver() {
  find "$pkgdir/usr/lib/modules" -mindepth 1 -maxdepth 1 -type d -printf '%f\n' \
    | head -1
}

_package() {
  pkgdesc="The Linux Kernel and modules - ${_desc} (prebuilt)"
  depends=('coreutils' 'kmod' 'mkinitcpio>=0.7')
  optdepends=(
    'linux-firmware: firmware images needed for some devices'
    'wireless-regdb: to set the correct wireless channels of your country'
    'grub: to get the automatic GRUB entry that boots the board DTB'
  )
  provides=("linux=${pkgver}")
  conflicts=('linux')
  install=${pkgname}.install

  _extract_pkg "${srcdir}/kernel-pkg" "$pkgdir"

  local kernver="$(_kernver)"
  [ -n "$kernver" ] || { echo "bin: 预编译包里没有 /usr/lib/modules/*" >&2; return 1; }

  # 预编译包里保留了指向源码树的 build 链接，bin 版没有源码树可指。
  rm -f "$pkgdir/usr/lib/modules/$kernver/build"

  # 触发 mkinitcpio 的 dummy 文件（main 版由 _package 写出）。
  install -d "${pkgdir}/usr/lib/initcpio/"
  echo "dummy file to trigger mkinitcpio to run" \
    > "${pkgdir}/usr/lib/initcpio/$kernver"

  echo "bin: kernelrelease = $kernver"
}

_package-headers() {
  pkgdesc="Header files and scripts for building modules for linux kernel - ${_desc} (prebuilt)"
  provides=("linux-headers=${pkgver}")
  conflicts=('linux-headers')

  _extract_pkg "${srcdir}/headers-pkg" "$pkgdir"

  local kernver="$(_kernver)"
  [ -d "$pkgdir/usr/lib/modules/$kernver/build" ] \
    || { echo "bin: headers 包里没有 build 目录" >&2; return 1; }

  echo "bin: headers for $kernver"
}

pkgname=("${pkgbase}" "${pkgbase}-headers")
for _p in ${pkgname[@]}; do
  eval "package_${_p}() {
    _package${_p#${pkgbase}}
  }"
done
