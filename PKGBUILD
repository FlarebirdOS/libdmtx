pkgname=libdmtx
pkgver=0.7.8
pkgrel=1
pkgdesc="A software for reading and writing Data Matrix 2D barcodes"
arch=('x86_64')
url="https://libdmtx.sourceforge.net/"
license=('LicenseRef-libdmtx')
depends=('glibc')
makedepends=('git')
source=(git+ssh://git@github.com/dmtx/libdmtx#tag=v${pkgver})
sha256sums=(0ad1fcf472cc785fb0f5ecb055a2568384fcb85a09175cb176b24bf76adaaa48)

prepare() {
    cd ${pkgname}

    autoreconf -vi
}

build() {
    cd ${pkgname}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
