pkgname=ed
pkgver=1.22.2
pkgrel=1
pkgdesc="A POSIX-compliant line-oriented text editor"
arch=('x86_64')
url="https://www.gnu.org/software/ed/ed.html"
license=('GPL-2.0-only')
depends=(
    'bash'
    'glibc'
)
options=('!emptydirs')
source=(https://ftp.gnu.org/gnu/ed/${pkgname}-${pkgver}.tar.lz)
sha256sums=(f58d15242056e15af76f13f34c60d890fa2a2d5cb0abef91c115e4d83794ffe3)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --prefix=/usr
        "CPPFLAGS=${CPPFLAGS}"
        "CFLAGS=${CFLAGS}"
        "LDFLAGS=${LDFLAGS}"
        "CC=${CHOST}-gcc"
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
