pkgname=mobile-broadband-provider-info
pkgver=20250613
pkgrel=1
pkgdesc="APN configuration presets for mobile broadband connections"
arch=('x86_64')
url="https://gitlab.gnome.org/GNOME/mobile-broadband-provider-info"
license=('CC-PDDC')
makedepends=(
    'libxslt'
    'meson'
)
source=(https://gitlab.gnome.org/GNOME/mobile-broadband-provider-info/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(b5168b7c886c6eac8bd844bb9aaaf12f3032444138d1d190e27772b5e55111ed)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
