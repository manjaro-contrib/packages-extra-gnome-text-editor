# Maintainer: Mark Wagie <mark at manjaro dot org>

pkgname=gnome-text-editor
pkgver=43.alpha1
pkgrel=1
pkgdesc="Simple text editor that focuses on session management"
arch=('x86_64')
url="https://gitlab.gnome.org/GNOME/gnome-text-editor"
license=('GPL3')
depends=('editorconfig-core-c' 'enchant' 'gtksourceview5' 'libadwaita')
makedepends=('git' 'itstool' 'meson')
checkdepends=('appstream-glib')
_commit=69666fa7ea0a2c8e980c14be0b5b99ab8bcc4e31  # tag/43.alpha1^0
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
  meson test -C build --print-errorlogs || :
}

package() {
  meson install -C build --destdir "$pkgdir"
}
