pkgname=svt-av1
pkgver=3.1.2
pkgrel=1
pkgdesc="Scalable Video Technology AV1 encoder and decoder"
arch=('x86_64')
url="https://gitlab.com/AOMediaCodec/SVT-AV1"
license=(
    'AOMPL-1.0'
    'BSD-2-Clause'
)
depends=('glibc')
makedepends=(
    'cmake'
    'nasm'
    'ninja'
)
source=(https://gitlab.com/AOMediaCodec/SVT-AV1/-/archive/v${pkgver}/SVT-AV1-v${pkgver}.tar.gz)
sha256sums=(d0d73bfea42fdcc1222272bf2b0e2319e9df5574721298090c3d28315586ecb1)

build() {
    cd SVT-AV1-v${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_SHARED_LIBS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd SVT-AV1-v${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
