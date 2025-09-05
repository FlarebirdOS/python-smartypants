pkgname=python-smartypants
pkgver=2.0.2
pkgrel=1
pkgdesc="Python with the SmartyPants"
arch=('x86_64')
url="https://github.com/leohemsted/smartypants.py"
license=('BSD-2-Clause')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/justinmayer/smartypants.py/releases/download/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(39d64ce1d7cc6964b698297bdf391bc12c3251b7f608e6e55d857cd7c5f800c6)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
