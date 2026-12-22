# Maintainer: Joseph Diaz
# Based on the AUR winecx PKGBUILD by Daniele Basso <d dot bass05 at proton dot me>

## links:
# https://www.codeweavers.com/crossover/source
# https://www.winehq.org
# https://gitlab.winehq.org/wine/wine

pkgname=winecx
pkgver=26.3.0
pkgrel=2
pkgdesc="CodeWeavers' CrossOver fork of Wine, built in pure WoW64 mode"
url="https://www.codeweavers.com/crossover/"
license=('LGPL-2.1-or-later')
arch=('x86_64')

# Pure WoW64 build: 32-bit Windows code runs through the 64-bit unix side,
# so no lib32-* dependencies are needed.
depends=(
  alsa-lib
  fontconfig
  freetype2
  gettext
  gnutls
  gst-plugins-base-libs
  libpcap
  libpulse
  libxcomposite
  libxcursor
  libxi
  libxinerama
  libxkbcommon
  libxrandr
  opencl-icd-loader
  pcsclite
  sdl2
  unixodbc
  v4l-utils
  wayland
  desktop-file-utils
  libgphoto2
)
makedepends=(
  libxxf86vm
  mesa
  vulkan-icd-loader
  autoconf
  bison
  flex
  mingw-w64-gcc
  opencl-headers
  perl
  vulkan-headers
)
_makeoptdeps=(
  ::alsa-plugins
  ::dosbox
  libcups::cups
  samba::samba
  sane::sane
)
for i in "${_makeoptdeps[@]}"; do
  [ -n "${i%%::*}" ] && makedepends+=("${i%%::*}")
  [ -n "${i##*::}" ] && optdepends+=("${i##*::}")
done

provides=(winecx-wow64)
conflicts=(winecx-wow64)
replaces=(winecx-wow64)

options=(!lto pestrip)

source=(
  "https://media.codeweavers.com/pub/crossover/source/crossover-sources-$pkgver.tar.gz"
  "30-win32-aliases.conf"
  "distversion.h"
)
b2sums=('5456f63ac935d3fd107b29465ad6c9aa40ae986fe00907e704410fbe00c52838443104af213f48dcd70e95280ba696dfbcd006dddc4242db856b36635999195d'
        '45db34fb35a679dc191b4119603eba37b8008326bd4f7d6bd422fbbb2a74b675bdbc9f0cc6995ed0c564cf088b7ecd9fbe2d06d42ff8a4464828f3c4f188075b'
        'efbb28d4cf6e60b75f269c19bb708049d85b3aaace819b6fcd4507b1f8b05bf745e7171ee57f504d89089952bc9081419669b69a8102e9bcd6d6b0f5ed9730ab')

_prefix=/opt/winecx

prepare() {
  # CrossOver's source tarball does not ship this header
  cp "$srcdir/distversion.h" "$srcdir/sources/wine/programs/winedbg/distversion.h"
}

build() {
  # Flags for the PE (mingw) cross-compiled side
  export CROSSCFLAGS="-O2 -pipe"
  export CROSSCXXFLAGS="-O2 -pipe"
  export CROSSLDFLAGS="-Wl,-O1"

  mkdir -p build
  cd build
  # --enable-archs with both x86_64 and i386 and a single 64-bit build tree
  # produces a pure (new-style) WoW64 Wine: no 32-bit unix libraries.
  ../sources/wine/configure \
    --prefix="$_prefix" \
    --libdir="$_prefix/lib" \
    --enable-archs=x86_64,i386 \
    --disable-tests \
    --enable-build-id
  make
}

package() {
  cd build
  make DESTDIR="$pkgdir" install

  # Wine 11 ships a single 'wine' loader for 32- and 64-bit programs; there is
  # no wine64 anymore. winecx64 is kept as an alias for compatibility.
  install -d -m755 "$pkgdir/usr/bin"
  ln -s "../..$_prefix/bin/wine" "$pkgdir/usr/bin/winecx"
  ln -s "../..$_prefix/bin/wine" "$pkgdir/usr/bin/winecx64"

  # font aliasing settings for win32 applications
  install -D -m644 "$srcdir/30-win32-aliases.conf" -t "$pkgdir$_prefix/share/fontconfig/conf.avail"
  install -d -m755 "$pkgdir$_prefix/share/fontconfig/conf.default"
  ln -s ../conf.avail/30-win32-aliases.conf "$pkgdir$_prefix/share/fontconfig/conf.default/30-win32-aliases.conf"
}

# vim:set ts=8 sts=2 sw=2 et:
