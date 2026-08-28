# Maintainer: Matthias Mailänder <matthias@mailaender.name>

pkgbase='python-style50'
pkgname=('python-style50')
_module='style50'
pkgver='3.0.0'
pkgrel=1
pkgdesc="Command-line program to check code against the CS50 style guide."
url="https://github.com/cs50/style50"
depends=('python' 'icdiff' 'autopep8' 'clang' 'python-cssbeautifier' 'python-jsbeautifier' 'python-magic' 'python-pycodestyle' 'python-sqlparse' 'python-termcolor' 'python-jinja')
optdepends=('python-djhtml: Django/Jinja template style checking')
makedepends=('python-build' 'python-installer' 'python-setuptools')
license=('GPLv3')
arch=('any')
source=("https://files.pythonhosted.org/packages/source/${_module::1}/$_module/${_module/-/_}-$pkgver.tar.gz")
sha256sums=('225ab8fa0deabd4d157d64442cbbcc6d6d8ded538a4c9af8402db0f233d5a99f')

build() {
    cd "${srcdir}/${_module}-${pkgver}"
    python -m build --wheel --no-isolation --outdir dist
}

package() {
    cd "${srcdir}/${_module}-${pkgver}"
    python -m installer --destdir="${pkgdir}" dist/*.whl
}
