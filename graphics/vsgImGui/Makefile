COMMENT =		Dear ImGui and ImPlot integration for VulkanSceneGraph

DIST_TUPLE =		github maisvendoo vsgImGui \
			eaf7f095d795a51ef8cf6d79fd193d5f349a5cd9 .
DIST_TUPLE +=		github ocornut imgui \
			993fa347495860ed44b83574254ef2a317d0c14f src/imgui
DIST_TUPLE +=		github epezent implot \
			f156599faefe316f7dd20fe6c783bf87c8bb6fd9 src/implot

PKGNAME =		vsgImGui-0.7.0.20260415

CATEGORIES =		graphics

HOMEPAGE =		https://github.com/maisvendoo/vsgImGui

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# MIT
PERMIT_PACKAGE =	Yes

SHARED_LIBS +=		vsgImGui 0.0

WANTLIB +=		${COMPILER_LIBCXX} m vsg vulkan

COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

BUILD_DEPENDS =		graphics/spirv-headers \
			graphics/spirv-tools

LIB_DEPENDS =		graphics/vsg \
			graphics/vulkan-loader

CONFIGURE_ARGS =	-DCMAKE_INSTALL_LIBDIR=lib \
			-DBUILD_SHARED_LIBS=ON \
			-DSHOW_DEMO_WINDOW=OFF

NO_TEST =		Yes

.include <bsd.port.mk>
