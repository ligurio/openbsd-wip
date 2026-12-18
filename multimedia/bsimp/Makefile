COMMENT =		minimalistic S3-backed audio library

MODGO_MODNAME =		github.com/akrylysov/bsimp
MODGO_VERSION =		v0.0.0-20260526170552-e2cc7b2b9e7b

DISTNAME =		bsimp-${MODGO_VERSION}
PKGNAME =		bsimp-0.0.20260526

CATEGORIES =		multimedia

HOMEPAGE =		https://github.com/akrylysov/bsimp

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# Apache-2.0
PERMIT_PACKAGE =	Yes

WANTLIB +=		c pthread

MODULES =		lang/go

# Upstream tests use an in-process fake S3 server (httptest + gofakes3),
# so they do not need network access or external services.
TEST_TARGET =		./...

post-install:
	${INSTALL_DATA_DIR} ${PREFIX}/share/examples/bsimp
	${INSTALL_DATA} ${FILESDIR}/bsimp.toml \
		${PREFIX}/share/examples/bsimp/bsimp.toml

.include "modules.inc"

.include <bsd.port.mk>
