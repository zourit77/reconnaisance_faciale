# Maintainer: Votre Nom <jerome@nuage66.net>
pkgname=facelogin
pkgver=1.0.0
pkgrel=1
pkgdesc="tool for unlocking linux session by facial recognition"
arch=('any')
url="https://github.com/zourit77/facelogin"+
license=('AGPL-3.0 license')
depends=('python' 'python-opencv' 'python-face_recognition' 'python-numpy' 'pam')
makedepends=('python-setuptools')
source=("facelogin-$pkgver.tar.gz")
sha256sums=('SKIP')

package() {
  cd "$srcdir/facelogin-$pkgver"

  install -dm755 "$pkgdir/etc/facelogin"
  install -dm755 "$pkgdir/usr/lib/security"
  install -dm755 "$pkgdir/usr/bin"

  cp -r src/facelogin "$pkgdir/usr/lib/python3.11/site-packages/"
  install -m755 src/scripts/facelogin-setup "$pkgdir/usr/bin/"
  install -m755 src/scripts/facelogin-auth "$pkgdir/usr/bin/"
  install -m644 src/pam/facelogin "$pkgdir/etc/pam.d/"
}
reconnaisance_faciale