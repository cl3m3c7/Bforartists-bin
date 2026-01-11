pkgname=bforartists-bin
pkgver=5.0.1
pkgrel=1
pkgdesc="Bforartists is a fork of the popular 3D software Blender, with the goal to improve the UI."
arch=('x86_64')
url="https://bforartists.de/"
license=('GPL')
options=('!strip')
depends=('glibc' 'bash' 'hicolor-icon-theme'
'libxkbcommon'
'libxi'
'libglvnd'
'libxt'
'libxfixes'
'libxxf86vm'
'libsm'
'libice'
'mesa'
'libxcrypt-compat'
'libxext'
'zstd'
'libxrender'
'libxcb'
'util-linux-libs'
'libdrm'
'ncurses'
'libx11'
'gcc-libs'
'zlib'
'opengl-driver'
'vulkan-driver')
optdepends=('cuda: Cycles renderer CUDA support'
            'intel-compute-runtime: Cycles renderer Intel OneAPI support'
	    'level-zero-loader: Cycles renderer Intel OneAPI support'
	    'intel-level-zero-raytracing-support: Intel OneAPI Raytracing Support'
            'libdecor: wayland support'
	    'hip-runtime-amd: HIP renderer AMD support')
provides=('bforartists')
conflicts=('bforartists')
source=("https://github.com/Bforartists/Bforartists/releases/download/v${pkgver}/Bforartists-${pkgver}-Linux.tar.xz"
	"x-bforartists.xml"
	"bforartists.thumbnailer")
sha256sums=('5997109e5da34e2a9ed3d972b3060bc5f55c1cce2bee9023eb6e5585e2974c89'
            '4f298a75aac2a57aab64387235916e45650d315cd14e6bc341a02532b0354f6a'
            'fc817bf6b6e4efc55e308e69fc49015bae9d59e8b5e708283f8b4350cb34712b')
package() {
	cd "$srcdir/Bforartists-$pkgver-Linux"
	mkdir -p "${pkgdir}/usr/lib/${pkgname}/"
	install -Dm755 {bforartists,bforartists-thumbnailer} "${pkgdir}/usr/lib/bforartists-bin/"
	install -Dm644 bforartists-symbolic.svg "${pkgdir}/usr/share/icons/hicolor/symbolic/apps/bforartists-symbolic.svg"
	install -Dm644 bforartists.svg "${pkgdir}/usr/share/icons/hicolor/scalable/apps/bforartists.svg"
	install -Dm644 readme.html "${pkgdir}/usr/share/doc/$pkgname/readme.html"
	install -Dm644 bforartists.desktop "${pkgdir}/usr/share/applications/bforartists.desktop"
	install -Dm644 "$srcdir/x-bforartists.xml" "${pkgdir}/usr/share/mime/application/x-bforartists.xml"
	install -Dm644 "$srcdir/bforartists.thumbnailer" "$pkgdir/usr/share/thumbnailers/bforartists.thumbnailer"
	
	cp -a -r "${pkgver:0:2}$((${string:2:1} + 1))" lib "${pkgdir}/usr/lib/${pkgname}"
	mkdir -p "$pkgdir/usr/share/licenses"
	cp -a -r -T license "${pkgdir}/usr/share/licenses/${pkgname}"
	pushd "${pkgdir}/usr/lib/${pkgname}/lib"
	for file in *.so*;
	do
		chmod 755 "$file"
	done
	popd
	pushd "${pkgdir}/usr/lib/${pkgname}/lib/mesa"
	for file in *.so*;
	do
		chmod 755 "$file"
	done
	popd

	install -Dm755 bforartists-launcher "$pkgdir/usr/bin/bforartists"
	install -Dm755 bforartists-softwaregl "$pkgdir/usr/bin/bforartists-softwaregl"
	if ! command -v blender-system-info &> /dev/null; then
		install -Dm755 blender-system-info.sh "$pkgdir/usr/bin/blender-system-info"
		sed -i 's/BASE_DIR=\$(dirname "\$0")/BASE_DIR=\/usr\/lib\/bforartists-bin/g' "$pkgdir/usr/bin/blender-system-info"
	fi
	ln -s "/usr/lib/$pkgname/bforartists-thumbnailer" "$pkgdir/usr/bin/bforartists-thumbnailer"
	sed -i 's/\$(dirname "\$(readlink -f "\$0")")/\/usr\/lib\/bforartists-bin/g' "$pkgdir/usr/bin/bforartists"
	sed -i 's/BF_DIST_BIN=\$(dirname "\$0")/BF_DIST_BIN=\/usr\/lib\/bforartists-bin/g' "$pkgdir/usr/bin/bforartists-softwaregl"
}
