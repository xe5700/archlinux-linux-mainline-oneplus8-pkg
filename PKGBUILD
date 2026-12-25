# Maintainer: xe5700 <xe5700@outlook.com>
# OnePlus 8 (instantnoodle / instantnoodlep) mainline kernel for aarch64
#
# NOTE: this package is arch=(aarch64). To build it on an x86_64 host
# (cross-compile with clang/LLVM), run:  makepkg -A
# (or --ignorearch), which is what this tree is set up for.

pkgbase=linux-oneplus8
_srcname=linux-7.3
_desc="OnePlus 8 (instantnoodle) mainline kernel"
pkgver=7.3.9
pkgrel=2
arch=('aarch64')
url="http://www.kernel.org/"
license=('GPL-2.0-only')
makedepends=('kmod' 'inetutils' 'bc' 'git' 'dtc' 'python'
             'clang' 'lld' 'llvm' 'pahole')
options=('!strip')
# OnePlus 8 kernel tree (upstream Linux 7.3.8 + oneplus8 support commits):
#   https://github.com/xe5700/archlinux-linux-mainline-oneplus8
# The tree is pinned to an exact commit so builds are reproducible.
# After pushing new commits, bump pkgrel and update the commit fragment
# below. Use '#branch=master' instead to always track the tip of master.
source=("linux-op8::git+https://github.com/xe5700/archlinux-linux-mainline-oneplus8.git#commit=4185945dbe2b88a5d4242882bef6f258e351a9ad"
        'config'
        'linux.preset'
        'grub-oneplus8.fragment'
        'oneplus8-grub-update'
        '90-oneplus8-grub.hook')
sha256sums=('SKIP'
            'ebd6721c1a9c5421069f2826a1fbb7bc0d554d88dc3dbb098e0b1cebf8da1b14'
            '73fdca55e375b3f44831b010242a0c28dd389d8085c06abb4b5d75b2ed4c2372'
            'SKIP'
            'SKIP'
            'SKIP')

prepare() {
  cd "${srcdir}/linux-op8"

  echo "Setting version..."
  echo "-$pkgrel" > localversion.10-pkgrel
  echo "${pkgbase#linux}" > localversion.20-pkgname

  cat "${srcdir}/config" > ./.config

  # Settle newly introduced Kconfig symbols without prompting.  Otherwise
  # "make prepare" in build() asks questions on a tty and fails with
  # "Error in reading or end of file" when stdin is not interactive.
  make ARCH=arm64 LLVM=1 olddefconfig
}

build() {
  cd "${srcdir}/linux-op8"

  export ARCH=arm64
  export LLVM=1          # use clang/ld.lld for cross compilation

  # get kernel version
  make prepare
  make -s kernelrelease > version

  # build!
  unset LDFLAGS
  make ${MAKEFLAGS} Image Image.gz modules
  # Generate device tree blobs with symbols to support applying device tree overlays in U-Boot
  make ${MAKEFLAGS} DTC_FLAGS="-@" dtbs
}

_package() {
  pkgdesc="The Linux Kernel and modules - ${_desc}"
  depends=('coreutils' 'kmod' 'mkinitcpio>=0.7')
  optdepends=(
    'linux-firmware: firmware images needed for some devices'
    'wireless-regdb: to set the correct wireless channels of your country'
    'grub: to get the automatic GRUB entry that boots the board DTB'
  )
  provides=("linux=${pkgver}")
  conflicts=('linux')
  install=${pkgname}.install

  cd "${srcdir}/linux-op8"
  local kernver="$(<version)"
  local modulesdir="$pkgdir/usr/lib/modules/$kernver"

  echo "Installing boot image and dtbs..."
  install -Dm644 arch/arm64/boot/Image{,.gz} -t "${pkgdir}/boot"
  make INSTALL_DTBS_PATH="${pkgdir}/boot/dtbs" dtbs_install

  echo "Installing modules..."
  make INSTALL_MOD_PATH="$pkgdir/usr" INSTALL_MOD_STRIP=1 DEPMOD=/doesnt/exist modules_install

  # remove build link
  rm "$modulesdir"/build

  # sed expression for following substitutions
  local _subst="
    s|%PKGBASE%|${pkgbase}|g
    s|%KERNVER%|${kernver}|g
  "

  # install mkinitcpio preset file
  # write to a real file instead of `install /dev/stdin`: stat() on a pipe
  # via /proc/self/fd fails on some hosts.
  install -d "${pkgdir}/etc/mkinitcpio.d"
  sed "${_subst}" "${srcdir}/linux.preset" \
    > "${pkgdir}/etc/mkinitcpio.d/${pkgbase}.preset"
  chmod 644 "${pkgdir}/etc/mkinitcpio.d/${pkgbase}.preset"

  # GRUB integration.  A device tree must be passed explicitly on this board
  # (the firmware DTB lacks the 0x80b00000 reservation and the SoC resets on
  # the first write there), and stock grub-mkconfig never emits a `devicetree`
  # line.  So ship a fragment that does, named 09_* so it sorts before 10_linux
  # and therefore becomes the FIRST menu entry -- with GRUB_DEFAULT=saved and no
  # saved entry, GRUB then boots it by default.
  echo "Installing GRUB integration..."
  local _subst_grub="
    s|%PKGBASE%|${pkgbase}|g
    s|%KERNVER%|${kernver}|g
  "
  install -d "${pkgdir}/etc/grub.d"
  sed "${_subst_grub}" "${srcdir}/grub-oneplus8.fragment" \
    > "${pkgdir}/etc/grub.d/09_oneplus8"
  chmod 755 "${pkgdir}/etc/grub.d/09_oneplus8"

  install -Dm755 "${srcdir}/oneplus8-grub-update" \
    "${pkgdir}/usr/bin/oneplus8-grub-update"
  install -Dm644 "${srcdir}/90-oneplus8-grub.hook" \
    "${pkgdir}/usr/share/libalpm/hooks/90-oneplus8-grub.hook"

  # rather than use another hook (90-linux.hook) rely on mkinitcpio's 90-mkinitcpio-install.hook
  # which avoids a double run of mkinitcpio that can occur
  install -d "${pkgdir}/usr/lib/initcpio/"
  echo "dummy file to trigger mkinitcpio to run" > "${pkgdir}/usr/lib/initcpio/$(<version)"
}

_package-headers() {
  pkgdesc="Header files and scripts for building modules for linux kernel - ${_desc}"
  provides=("linux-headers=${pkgver}")
  conflicts=('linux-headers')

  cd "${srcdir}/linux-op8"
  local builddir="$pkgdir/usr/lib/modules/$(<version)/build"

  echo "Installing build files..."
  install -Dt "$builddir" -m644 .config Makefile Module.symvers System.map \
    localversion.* version vmlinux
  install -Dt "$builddir/kernel" -m644 kernel/Makefile
  install -Dt "$builddir/arch/arm64" -m644 arch/arm64/Makefile
  cp -r --no-preserve=ownership -t "$builddir" scripts

  # add xfs and shmem for aufs building
  mkdir -p "$builddir"/{fs/xfs,mm}

  echo "Installing headers..."
  cp -r --no-preserve=ownership -t "$builddir" include
  cp -r --no-preserve=ownership -t "$builddir/arch/arm64" arch/arm64/include
  install -Dt "$builddir/arch/arm64/kernel" -m644 arch/arm64/kernel/asm-offsets.s
  mkdir -p "$builddir/arch/arm"
  cp -r --no-preserve=ownership -t "$builddir/arch/arm" arch/arm/include

  install -Dt "$builddir/drivers/md" -m644 drivers/md/*.h
  install -Dt "$builddir/net/mac80211" -m644 net/mac80211/*.h

  # https://bugs.archlinux.org/task/13146
  install -Dt "$builddir/drivers/media/i2c" -m644 drivers/media/i2c/msp3400-driver.h

  # https://bugs.archlinux.org/task/20402
  install -Dt "$builddir/drivers/media/usb/dvb-usb" -m644 drivers/media/usb/dvb-usb/*.h
  install -Dt "$builddir/drivers/media/dvb-frontends" -m644 drivers/media/dvb-frontends/*.h
  install -Dt "$builddir/drivers/media/tuners" -m644 drivers/media/tuners/*.h

  # https://bugs.archlinux.org/task/71392
  install -Dt "$builddir/drivers/iio/common/hid-sensors" -m644 drivers/iio/common/hid-sensors/*.h

  echo "Installing KConfig files..."
  find . -name 'Kconfig*' -exec install -Dm644 {} "$builddir/{}" \;

  echo "Removing unneeded architectures..."
  local arch
  for arch in "$builddir"/arch/*/; do
    [[ $arch = */arm64/ || $arch == */arm/ ]] && continue
    echo "Removing $(basename "$arch")"
    rm -r "$arch"
  done

  echo "Removing documentation..."
  rm -r "$builddir/Documentation"

  echo "Removing broken symlinks..."
  find -L "$builddir" -type l -printf 'Removing %P\n' -delete

  echo "Removing loose objects..."
  find "$builddir" -type f -name '*.o' -printf 'Removing %P\n' -delete

  echo "Stripping build tools..."
  local file
  while read -rd '' file; do
    case "$(file -bi "$file")" in
      application/x-sharedlib\;*)      # Libraries (.so)
        strip -v $STRIP_SHARED "$file" ;;
      application/x-archive\;*)        # Libraries (.a)
        strip -v $STRIP_STATIC "$file" ;;
      application/x-executable\;*)     # Binaries
        strip -v $STRIP_BINARIES "$file" ;;
      application/x-pie-executable\;*) # Relocatable binaries
        strip -v $STRIP_SHARED "$file" ;;
    esac
  done < <(find "$builddir" -type f -perm -u+x ! -name vmlinux -print0)

  echo "Adding symlink..."
  mkdir -p "$pkgdir/usr/src"
  ln -sr "$builddir" "$pkgdir/usr/src/$pkgbase"
}

pkgname=("${pkgbase}" "${pkgbase}-headers")
for _p in ${pkgname[@]}; do
  eval "package_${_p}() {
    _package${_p#${pkgbase}}
  }"
done