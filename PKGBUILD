pkgname=xorg-xmodmap
pkgver=1.0.11
pkgrel=1
pkgdesc="Utility for modifying keymaps and button mappings"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT AND MIT-open-group')
groups=('xorg-apps' 'xorg')
depends=('libx11')
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(9a2f8168f7b0bc382828847403902cb6bf175e17658b36189eac87edda877e81)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
