COMMENT =		real-time collaborative editor

MODGO_MODNAME =		github.com/ether/etherpad-go
MODGO_VERSION =		v0.7.0

DISTNAME =		etherpad-go-${MODGO_VERSION}

# Patches are applied in WRKDIST; use the Go module source directory.
WRKDIST =		${WRKSRC}

CATEGORIES =		www

HOMEPAGE =		https://github.com/ether/etherpad-go

MAINTAINER =		Sergey Bronnikov <estetus@gmail.com>

# Apache-2.0; the bundled sheet frontend includes GPL-3.0-only code
PERMIT_PACKAGE =	Yes

WANTLIB +=		c pthread

MODULES =		lang/go

# modernc.org/libc and modernc.org/sqlite support only these OpenBSD
# architectures.
ONLY_FOR_ARCHS =	amd64 arm64

# Upstream tests need Docker, PostgreSQL, MySQL and Playwright.
NO_TEST =		Yes

post-install:
	${INSTALL_DATA_DIR} ${PREFIX}/share/examples/etherpad-go
	${INSTALL_DATA} ${FILESDIR}/settings.json \
		${PREFIX}/share/examples/etherpad-go/settings.json

.include "modules.inc"

.include <bsd.port.mk>
