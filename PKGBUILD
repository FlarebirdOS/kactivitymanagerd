pkgname=kactivitymanagerd
pkgver=6.5.0
pkgrel=1
pkgdesc="System service to manage user activities and track the usage patterns"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kglobalaccel'
    'ki18n'
    'kio'
    'kservice'
    'kxmlgui'
    'qt6-qtbase'
)
makedepends=(
    'boost'
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(a30b230cbde8ed21b0b494235515ebbfeec916f7fe4f15bbb927546846783e98)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
