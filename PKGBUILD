pkgname=codium
pkgver=1.143.17232
pkgrel=1
pkgdesc="Binary releases of VSCodium"
arch=('x86_64')
url="https://vscodium.com"
license=('MIT')
options=('!debug' 'strip')

depends=(
  'gtk3'
  'libxss'
  'nss'
  'alsa-lib'
  'libnotify'
  'libsecret'
)
optdepends=('gnome-keyring: keyring support')

conflicts=('visual-studio-code-bin')
provides=('vscode')

source=(
  "codium-${pkgver}.tar.gz::https://github.com/VSCodium/vscodium/releases/download/${pkgver}/VSCodium-linux-x64-${pkgver}.tar.gz"
  "codium.desktop"
)

sha256sums=('SKIP' 'SKIP')

package() {
  cd "$srcdir"

  install -d "${pkgdir}/opt/codium"
  find . -maxdepth 1 ! -name '.' ! -name '..' ! -name 'codium.desktop' \
    -exec cp -r -t "${pkgdir}/opt/codium" -- {} +

  install -d "${pkgdir}/usr/bin"
  ln -s /opt/codium/bin/codium "${pkgdir}/usr/bin/codium"

  install -Dm644 codium.desktop \
    "${pkgdir}/usr/share/applications/codium.desktop"

  install -Dm644 \
    "${pkgdir}/opt/codium/resources/app/resources/linux/code.png" \
    "${pkgdir}/usr/share/icons/hicolor/512x512/apps/vscodium.png"

  install -Dm644 \
    "${pkgdir}/opt/codium/resources/app/LICENSE.txt" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  # Strip non-English Electron locale files
  find "${pkgdir}/opt/codium" -type f -path "*/locales/*.pak" \
    ! -name "en-US.pak" ! -name "en-GB.pak" -delete
}
