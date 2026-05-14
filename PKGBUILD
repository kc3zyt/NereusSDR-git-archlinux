pkgname=nereussdr-git
_pkgname=nereussdr
pkgver=r2461.bbab84aa
pkgrel=1
pkgdesc="port of thetis to Linux"
arch=('x86_64' 'aarch64')
url="https://github.com/boydsoftprez/NereusSDR"
license=('GPLv3')
makedepends=('cmake' 'ninja' 'pkgconf' 'fftw' 'qt6-base' 'qt6-multimedia' 'qt6-shadertools' 'qt6-svg')
source=("${_pkgname}::git+https://github.com/boydsoftprez/NereusSDR"
	"NereusSDR.desktop")
sha256sums=('SKIP'
            'ba038c091781cd2a7c14219602cfd69a430857e973cfc0b4342a9c95c4841805')


pkgver() {
	cd "${srcdir}/${_pkgname}"

	printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}


build() {
	cd "${srcdir}/${_pkgname}"
	cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo
	cmake --build build
}
package() {
	install -Dm644 "NereusSDR.desktop" "${pkgdir}/usr/share/applications/NereusSDR.desktop"
	cd "${srcdir}/${_pkgname}"
	install -Dm755 "build/NereusSDR" "${pkgdir}/usr/bin/NereusSDR"
	install -Dm644 "resources/icons/NereusSDR.iconset/icon_256x256.png" "${pkgdir}/usr/share/icons/hicolor/256x256/apps/NereusSDR.png"
}
