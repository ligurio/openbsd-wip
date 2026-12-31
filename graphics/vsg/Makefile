COMMENT =		Vulkan and C++17 scene graph library

DIST_TUPLE =		github vsg-dev VulkanSceneGraph v1.1.18 .

PKGNAME =		vsg-1.1.18

CATEGORIES =		graphics

HOMEPAGE =		https://github.com/vsg-dev/VulkanSceneGraph

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# MIT
PERMIT_PACKAGE =	Yes

SHARED_LIBS +=		vsg 0.0

WANTLIB +=		${COMPILER_LIBCXX} SPIRV vulkan glslang \
			glslang-default-resource-limits m xcb

COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

BUILD_DEPENDS =		graphics/spirv-headers \
			graphics/spirv-tools

LIB_DEPENDS =		graphics/glslang \
			graphics/vulkan-loader

CONFIGURE_ARGS =	-DCMAKE_INSTALL_LIBDIR=lib \
			-DBUILD_SHARED_LIBS=ON \
			-DVSG_SUPPORTS_ShaderCompiler=ON \
			-DVSG_SUPPORTS_ShaderOptimizer=OFF \
			-DVSG_SUPPORTS_Windowing=ON

NO_TEST =		Yes

.include <bsd.port.mk>
