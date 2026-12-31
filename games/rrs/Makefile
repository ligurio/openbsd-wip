COMMENT =		Russian Railway Simulator

DIST_TUPLE =		github maisvendoo RRS v1.10.0 .

PKGNAME =		rrs-1.10.0

CATEGORIES =		games

HOMEPAGE =		https://rusrailsim.ru/

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# GPLv2
PERMIT_PACKAGE =	Yes

WANTLIB +=		${COMPILER_LIBCXX} GL Qt6Core Qt6Gui Qt6Network \
			Qt6OpenGL Qt6Widgets Qt6Xml vulkan c ktx lua5.4 m \
			openal vsg vsgImGui vsgXchange

COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

MODCMAKE_USE_SHARED_LIBS =	No

BUILD_DEPENDS =		devel/sol2 \
			graphics/spirv-headers \
			graphics/spirv-tools \
			graphics/vulkan-headers \
			x11/qt6/qttools

LIB_DEPENDS =		audio/openal \
			graphics/ktx-software \
			graphics/vsg \
			graphics/vsgImGui \
			graphics/vsgXchange \
			graphics/vulkan-loader \
			lang/lua/5.4 \
			x11/qt6/qtbase

RUN_DEPENDS =		devel/xdg-utils

CONFIGURE_ARGS =	-DCMAKE_INSTALL_PREFIX=${PREFIX}/libexec/rrs \
			-DCMAKE_PREFIX_PATH=${LOCALBASE} \
			-DLUA_INCLUDE_DIR=${LOCALBASE}/include/lua-5.4 \
			-DLUA_LIBRARY=${LOCALBASE}/lib/liblua5.4.so.5.4 \
			-DCLIENT_BUILD=ON \
			-DBUILD_TESTING=OFF \
			-DCMAKE_POLICY_VERSION_MINIMUM=3.5

SUBST_VARS =		TRUEPREFIX

NO_TEST =		Yes

do-install:
	${LOCALBASE}/bin/cmake --install ${WRKBUILD}
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/bin
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/lib
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/modules
	${INSTALL_PROGRAM_DIR} ${PREFIX}/bin
	@cp -R ${WRKDIR}/bin/. ${PREFIX}/libexec/rrs/bin/
	@cp -R ${WRKDIR}/lib/. ${PREFIX}/libexec/rrs/lib/
	@cp -R ${WRKDIR}/modules/. ${PREFIX}/libexec/rrs/modules/
	@cp -R ${WRKSRC}/cfg ${PREFIX}/libexec/rrs/cfg
	@cp -R ${WRKSRC}/fonts ${PREFIX}/libexec/rrs/fonts
	@cp -R ${WRKSRC}/themes ${PREFIX}/libexec/rrs/themes
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/data/models
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/data/sounds
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/data/animations
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/data/shaders
	@cp -R ${WRKSRC}/data/models_ktx/. ${PREFIX}/libexec/rrs/data/models/
	@cp -R ${WRKSRC}/data/sounds/. ${PREFIX}/libexec/rrs/data/sounds/
	@cp -R ${WRKSRC}/data/animations/. ${PREFIX}/libexec/rrs/data/animations/
	@cp -R ${WRKSRC}/data/shaders/. ${PREFIX}/libexec/rrs/data/shaders/
	${INSTALL_DATA_DIR} ${PREFIX}/libexec/rrs/routes
	@cp -R ${WRKSRC}/routes/experimental-polygon_v2.0_ktx/. \
		${PREFIX}/libexec/rrs/routes/experimental-polygon_v2.0/
	@echo '#!/bin/sh' > ${PREFIX}/bin/rrs
	@echo 'exec ${LOCALBASE}/libexec/rrs/bin/launcher "$$@"' >> ${PREFIX}/bin/rrs
	@chmod 755 ${PREFIX}/bin/rrs
.for _b in simulator viewer route_editor
	@echo '#!/bin/sh' > ${PREFIX}/bin/rrs-${_b}
	@echo 'exec ${LOCALBASE}/libexec/rrs/bin/${_b} "$$@"' >> \
		${PREFIX}/bin/rrs-${_b}
	@chmod 755 ${PREFIX}/bin/rrs-${_b}
.endfor

.include <bsd.port.mk>
