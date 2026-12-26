# Maintainer: Christian Wichmann <christian@overcoded.dev>
# Contributor: Vincent Ceylan <aur@egn.mozmail.com>
# Contributor: Posi <posi1981@gmail.com>
# Contributor: Linus Dierheimer <Linus@Dierheimer.de>

pkgname=festnetz-check-bin
pkgver=3.13.0
pkgrel=1
pkgdesc="Der Festnetz-Check erlaubt es Ihnen, die tatsächliche Datenübertragungsrate Ihres Breitbandanschlusses zu messen. Weitere Informationen erhalten Sie unter https://breitbandmessung.de"
arch=('x86_64')
license=('custom:proprietary-zafaco-GmbH')
url="https://breitbandmessung.de/festnetz"
options=('!strip')
source=("Festnetz-Check-linux-${pkgver}.deb::https://download.breitbandmessung.de/bbm/Festnetz-Check-linux.deb" "LICENSE")
sha256sums=("551a5ca1648d490a9e562bdb1c076d153a49244727f831e60347482d5886f883" "SKIP")
depends=("net-tools")
makedepends=("asar")
provides=("festnetz-check=${pkgver}")
conflicts=("breitbandmessung" "festnetz-check")
# the app was renamed from breitbandmessung to festnetz-check in version 3.13.0
replaces=("breitbandmessung<3.13.0")

build() {
    _builddir="${srcdir}/${pkgver}-${pkgrel}"
    mkdir -p "${_builddir}"

    tar --extract --overwrite --file=data.tar.xz --directory="${_builddir}"

    cd "${_builddir}/opt/Festnetz-Check/resources/"

    _unpatched="lsbRelease()"
    _patched='{ "distributorID": "Debian", "release": "8", "description": "Debian" }'

    asar e app.asar unpacked/
    sed -i "s/${_unpatched}/${_patched}/g" unpacked/build/electron.js
    asar p unpacked/ app.asar
    rm -rf unpacked/
}

package() {
    cp -a "${srcdir}/${pkgver}-${pkgrel}/." "${pkgdir}"

    #Create /usr/bin symlink
    mkdir -p "${pkgdir}/usr/bin/"
    ln -sf "/opt/Festnetz-Check/breitbandmessung" "${pkgdir}/usr/bin/breitbandmessung"

    chmod -R go-w "${pkgdir}/usr"

    install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
