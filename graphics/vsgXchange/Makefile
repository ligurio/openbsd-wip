COMMENT =		VulkanSceneGraph data loader integration

DIST_TUPLE =		github vsg-dev vsgXchange v1.1.15 .

PKGNAME =		vsgXchange-1.1.15

CATEGORIES =		graphics

HOMEPAGE =		https://github.com/vsg-dev/vsgXchange

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# MIT
PERMIT_PACKAGE =	Yes

SHARED_LIBS +=		vsgXchange 0.0

WANTLIB +=		${COMPILER_LIBCXX} assimp c freetype ktx m vsg \
			vulkan z

COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

BUILD_DEPENDS =		graphics/spirv-headers \
			graphics/spirv-tools

LIB_DEPENDS =		graphics/ktx-software \
			graphics/vsg \
			graphics/vulkan-loader \
			multimedia/assimp

CONFIGURE_ARGS =	-DCMAKE_INSTALL_LIBDIR=lib \
			-DBUILD_SHARED_LIBS=ON \
			-DvsgXchange_ktx=ON \
			-DvsgXchange_assimp=ON \
			-DvsgXchange_freetype=ON \
			-DvsgXchange_curl=OFF \
			-DvsgXchange_GDAL=OFF \
			-DvsgXchange_openexr=OFF \
			-DvsgXchange_OSG=OFF \
			-DvsgXchange_meshoptimizer=OFF \
			-DvsgXchange_draco=OFF

NO_TEST =		Yes

.include <bsd.port.mk>
