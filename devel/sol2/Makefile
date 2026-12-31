COMMENT =		C++ binding library for Lua

DIST_TUPLE =		github maisvendoo sol2 c1f95a773c6f8f4fde8ca3efe872e7286afe4444 .
PKGNAME =		sol2-3.5.0.20250307

CATEGORIES =		devel

HOMEPAGE =		https://github.com/ThePhD/sol2

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# MIT
PERMIT_PACKAGE =	Yes

MODULES =		devel/cmake

BUILD_DEPENDS =		lang/lua/5.4

NO_TEST =		Yes

CONFIGURE_ARGS =	-DLUA_INCLUDE_DIR=${LOCALBASE}/include/lua-5.4 \
			-DLUA_LIBRARY=${LOCALBASE}/lib/liblua5.4.so.5.4 \
			-DSOL2_BUILD_LUA=OFF \
			-DSOL2_TESTS=OFF \
			-DSOL2_EXAMPLES=OFF \
			-DSOL2_SINGLE=OFF \
			-DSOL2_DOCS=OFF \
			-DCMAKE_POLICY_VERSION_MINIMUM=3.5

.include <bsd.port.mk>
