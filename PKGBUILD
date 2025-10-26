pkgname=(
    plasma-workspace
    plasma-x11-session
)
pkgbase=plasma-workspace
pkgver=6.5.0
pkgrel=1
pkgdesc="KDE Plasma Workspace"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'accountsservice'
    'appstream-qt'
    'bash'
    'dbus'
    'fontconfig'
    'freetype2'
    'gcc-libs'
    'glibc'
    'icu'
    'kactivitymanagerd'
    'karchive'
    'kauth'
    'kbookmarks'
    'kcmutils'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kdeclarative'
    'kde-cli-tools'
    'kded'
    'kglobalaccel'
    'kguiaddons'
    'kholidays'
    'ki18n'
    'kiconthemes'
    'kidletime'
    'kio'
    'kio-extras'
    'kio-fuse'
    'kirigami'
    'kirigami-addons'
    'kitemmodels'
    'kjobwidgets'
    'knewstuff'
    'knighttime'
    'knotifications'
    'knotifyconfig'
    'kpackage'
    'kparts'
    'kpipewire'
    'kquickcharts'
    'krunner'
    'kscreenlocker'
    'kservice'
    'kstatusnotifieritem'
    'ksvg'
    'ksystemstats'
    'ktexteditor'
    'ktextwidgets'
    'kuserfeedback'
    'kwallet'
    'kwayland'
    'kwidgetsaddons'
    'kwin'
    'kwindowsystem'
    'kxmlgui'
    'layer-shell-qt'
    'libcanberra'
    'libice'
    'libkexiv2'
    'libksysguard'
    'libplasma'
    'libqalculate'
    'libsm'
    'libx11'
    'libxau'
    'libxcb'
    'libxcrypt'
    'libxcursor'
    'libxfixes'
    'libxft'
    'libxtst'
    'milou'
    'ocean-sound-theme'
    'plasma5support'
    'plasma-activities'
    'plasma-activities-stats'
    'prison'
    'qt6-qt5compat'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'qt6-qtlocation'
    'qt6-qtpositioning'
    'qt6-qtsvg'
    'qt6-qttools'
    'qt6-qtvirtualkeyboard'
    'solid'
    'systemd-libs'
    'wayland'
    'xcb-util'
    'xcb-util-cursor'
    'xcb-util-image'
    'xorg-xmessage'
    'xorg-xrdb'
    'xorg-xwayland'
    'zlib'
)
makedepends=(
    'baloo'
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
    'networkmanager-qt'
    'phonon'
    'plasma-wayland-protocols'
    'qcoro'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(6491eafbfabc5335c5c7a7b6d6884a11f91075587b4912401cffe830966f2f20)

build() {
    cd ${pkgbase}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D GLIBC_LOCALE_GEN=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package_plasma-workspace() {
    depends+=('plasma-integration')

    cd ${pkgbase}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    rm -r ${pkgdir}/usr/share/xsessions/plasmax11.desktop
}

package_plasma-x11-session() {
    pkgdesc='Plasma X11 session'
    depends=(
        'kwin-x11'
        'plasma-workspace'
    )

    cd ${pkgbase}-${pkgver}

    install -Dm644 flarebird-build/login-sessions/plasmax11.desktop -t ${pkgdir}/usr/share/xsessions
}
