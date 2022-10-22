# Maintainer: Mark Wagie <mark at manjaro dot org>

pkgname=gnome-text-editor
pkgver=43.1
pkgrel=2
pkgdesc="Simple text editor that focuses on session management"
arch=('x86_64')
url="https://gitlab.gnome.org/GNOME/gnome-text-editor"
license=('GPL3')
depends=('editorconfig-core-c' 'enchant' 'gtksourceview5' 'libadwaita')
makedepends=('git' 'itstool' 'meson')
checkdepends=('appstream-glib')
_commit=42628b17deb3b90bc3846345449fa891ea3dc4f4 # tag/43.1^0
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
}

package() {
  meson install -C build --destdir "$pkgdir"
}
