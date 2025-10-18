pkgname=(
    libtracefs
    libtracefs-docs
)
pkgbase=libtracefs
pkgver=1.8.2
pkgrel=1
pkgdesc="Linux kernel trace file system library"
arch=('x86_64')
url="https://git.kernel.org/pub/scm/libs/libtrace/libtracefs.git/about/"
license=(
  'GPL-2.0-only'
  'LGPL-2.1-only'
)
makedepends=(
    'libtraceevent'
    'python-asciidoc'
    'xmlto'
)
source=(https://git.kernel.org/pub/scm/libs/libtrace/libtracefs.git/snapshot/${pkgbase}-${pkgver}.tar.gz
    libtracefs-1.2.0-docs_makefile.patch
    libtracefs-1.6.1-ldflags.patch)
sha256sums=(255980e1da5648fbbc32777ed8457b485b2b96f3449674610b46d9c437271209
    d148daaa1935a0a09f577410818c16faca505b595534bf31a7c4ebc2f0df670b
    e384c667d1632b655c56a0c590768645d836dc714d7bcbd22285a52f9444c493)

prepare() {
    cd ${pkgbase}-${pkgver}

    patch -Np1 -i ${srcdir}/libtracefs-1.2.0-docs_makefile.patch
    patch -Np1 -i ${srcdir}/libtracefs-1.6.1-ldflags.patch
}

build() {
    cd ${pkgbase}-${pkgver}

    make CC="${CHOST}-gcc"
    make CC="${CHOST}-gcc" sqlhist
    make CC="${CHOST}-gcc" doc
}

package_libtracefs() {
    depends=(
        'glibc'
        'libtraceevent'
    )

    cd ${pkgbase}-${pkgver}

    make libdir_relative=lib64 prefix=/usr DESTDIR=${pkgdir} install
    make libdir_relative=lib64 prefix=/usr DESTDIR=${pkgdir} install -C  Documentation

    install -vDm 755 bin/sqlhist -t ${pkgdir}/usr/bin/

     _pick libtracefs-docs ${pkgdir}/usr/share/doc

}

package_libtracefs-docs() {
    pkgdesc+=" - documentation"

    mv -v ${pkgname}/* ${pkgdir}

    mv ${pkgdir}/usr/share/doc/{libtracefs-doc,${pkgbase}-${pkgver}}
}
