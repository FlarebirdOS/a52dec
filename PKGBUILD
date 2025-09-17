pkgname=a52dec
pkgver=0.8.0
pkgrel=1
pkgdesc="Library for decoding ATSC A/52 (AC-3) audio streams"
arch=('x86_64')
url="https://git.adelielinux.org/community/a52dec"
license=('GPL-2.0-only')
depends=('glibc')
source=(https://distfiles.adelielinux.org/source/a52dec/${pkgname}-${pkgver}.tar.gz)
sha256sums=(03c181ce9c3fe0d2f5130de18dab9bd8bc63c354071515aa56983c74a9cffcc9)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-shared
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    cp liba52/a52_internal.h ${pkgdir}/usr/include/a52dec
}
