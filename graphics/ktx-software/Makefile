COMMENT =		Khronos KTX texture container library

DIST_TUPLE =		github KhronosGroup KTX-Software \
			983695c105618462b8e96458b378222e99faec98 .
PKGNAME =		ktx-software-4.4.2.20261118

CATEGORIES =		graphics

HOMEPAGE =		https://github.com/KhronosGroup/KTX-Software

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# Apache-2.0
PERMIT_PACKAGE =	Yes

SHARED_LIBS +=		ktx 0.0

WANTLIB +=		${COMPILER_LIBCXX} m

COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

BUILD_DEPENDS =		shells/bash

CONFIGURE_ARGS =	-DCMAKE_INSTALL_LIBDIR=lib \
			-DKTX_GIT_VERSION_FULL=v4.4.2 \
			-DKTX_FEATURE_TESTS=OFF \
			-DKTX_FEATURE_TOOLS=OFF \
			-DKTX_FEATURE_TOOLS_CTS=OFF \
			-DKTX_FEATURE_DOC=OFF \
			-DKTX_FEATURE_JNI=OFF \
			-DKTX_FEATURE_PY=OFF \
			-DKTX_FEATURE_JS=OFF \
			-DKTX_FEATURE_LOADTEST_APPS=OFF \
			-DLIBKTX_FEATURE_VK_UPLOAD=ON \
			-DLIBKTX_FEATURE_GL_UPLOAD=OFF \
			-DLIBKTX_VERSION_READ_ONLY=OFF

NO_TEST =		Yes

.include <bsd.port.mk>
