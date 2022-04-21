# Maintainer: Mark Wagie <mark at manjaro dot org>

pkgname=gnome-text-editor
pkgver=42.1
pkgrel=1
pkgdesc="Simple text editor that focuses on session management"
arch=('x86_64')
url='https://gitlab.gnome.org/GNOME/gnome-text-editor'
license=('GPL3')
depends=('enchant' 'gtksourceview5' 'libadwaita')
makedepends=('git' 'itstool' 'meson')
checkdepends=('appstream-glib')
changelog="$pkgname-NEWS"
_commit=7e4c46fa9eeace95a7bf722f94d65e3b23502326
source=("git+https://gitlab.gnome.org/GNOME/gnome-text-editor.git#commit=$_commit")
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/$pkgname"
  git describe --tags | sed 's/-/+/g'
}

build() {
  arch-meson "$pkgname" build
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs

  # Validate appstream file test fails
#  meson test 'Validate desktop file' -C build --print-errorlogs
}

package() {
  meson install -C build --destdir "$pkgdir"
}
