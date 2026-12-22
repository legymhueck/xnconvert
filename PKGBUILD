# Maintainer: MicLeh <micleh at proton dot me>
_watch=("https://www.xnview.com/en/xnconvert" ">Version (\d[\d.]*\d+)\b")

pkgname=xnconvert
pkgver=1.118.0
pkgrel=1
pkgdesc="A powerful batch image-converter and resizer."
url="https://www.xnview.com/en/xnconvert"
arch=("x86_64")
license=("custom")
depends=(
  "fontconfig"
  "freetype2"
  "gtk3"
  "libglvnd"
  "libx11"
  "libxcb"
  "libxcomposite"
  "libxcursor"
  "libxdamage"
  "libxext"
  "libxfixes"
  "libxi"
  "libxinerama"
  "libxrandr"
  "libxrender"
  "libxkbcommon-x11"
  "wayland"
  "xcb-util-image"
  "xcb-util-keysyms"
  "xcb-util-renderutil"
  "xcb-util-wm"
)
optdepends=(
  "aom: AVIF support"
  "dav1d: AVIF support"
  "glycin: additional image formats"
  "lcms2: color management support"
  "libheif: HEIF support"
  "libjxl: JPEG XL support"
  "openexr: OpenEXR support"
  "openjph: JPEG 2000 support"
)
source=(
  "${pkgname}.desktop"
  "XnConvert-linux-x64_${pkgver}.tgz::https://download.xnview.com/versions/XnConvert/XnConvert-${pkgver}-linux-x64.tgz"
)
sha256sums=('3c85bfca539dd2e4b0310eead5a50aae6ed66a5a63b370dd1b622043c69a15b5'
            'b1678a13bb1dc232be5b118b79fe11dda887e0431294269e3a0fde2ed3ea377f')

package() {
  install -dm755 "${pkgdir}/opt/${pkgname}"
  cp -dr XnConvert/* "${pkgdir}/opt/${pkgname}"

  install -dm755 "${pkgdir}/usr/bin"
  ln -s /opt/${pkgname}/xnconvert.sh "${pkgdir}/usr/bin/${pkgname}"

  install -Dm644 "${pkgname}.desktop" "${pkgdir}/usr/share/applications/${pkgname}.desktop"
  install -Dm644 XnConvert/license.txt "${pkgdir}/usr/share/licenses/$pkgname/license.txt"
  install -Dm644 XnConvert/xnconvert.png "${pkgdir}/usr/share/icons/hicolor/64x64/apps/${pkgname}.png"

  rm "${pkgdir}/opt/${pkgname}/XnConvert.desktop"
  rm "${pkgdir}/opt/${pkgname}/xnconvert.png"
}
