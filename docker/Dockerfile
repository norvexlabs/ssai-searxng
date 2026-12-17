# Upstream SearXNG with this extension's settings baked in, published as one
# pinned image every deploy shape pulls.
#
# Upstream's image carries Void Linux's python3 package as it was when the image
# was built, with Void's package manager removed, so a CPython security fix only
# arrives with upstream's next image. This build keeps upstream's image whole —
# its application, its virtualenv, its entrypoint — and replaces only the
# interpreter's files (the python3 package: the binary, libpython, the standard
# library) with Void's current python3, from Void's own digest-pinned base. The
# virtualenv's compiled modules target the CPython 3.14 ABI, which every 3.14.x
# release keeps, so they load unchanged. Keep PYTHON3_PKG on the 3.14 series the
# virtualenv was built for; a version Void no longer serves fails the build.
ARG PYTHON3_PKG=python3-3.14.10_1

FROM ghcr.io/void-linux/void-glibc-busybox@sha256:f41b38286fc733130752aa79c7c0bef784f306624ced9fdac662dc2de14d84ad AS python
ARG PYTHON3_PKG
RUN set -eu; \
    xbps-install -Suy xbps; \
    xbps-install -y "$PYTHON3_PKG"; \
    mkdir /out; \
    xbps-query -f python3 | sed 's/ -> .*//' > /tmp/files; \
    /usr/bin/python3 -c 'import os, shutil, sys; \
[(os.makedirs(os.path.dirname("/out" + f), exist_ok=True), \
  os.symlink(os.readlink(f), "/out" + f) if os.path.islink(f) else shutil.copy2(f, "/out" + f)) \
 for f in open("/tmp/files").read().split() if os.path.lexists(f) and not os.path.isdir(f) or os.path.islink(f)]'; \
    /usr/bin/python3 -c 'import sys; v = sys.version_info; assert v[:2] == (3, 14), v'

FROM searxng/searxng:2026.12.16-8394d4f5b@sha256:dd79ab04f65f3a68b5fcf5530b6fb51958b2e1e965c9e771318571e600fcd5f2

# Drop upstream's standard library first, so no module of the older release is
# left beside the new one. The system site-packages holds only its README.
RUN rm -rf /usr/lib/python3.14
COPY --from=python /out/ /
# The interpreter and every compiled standard-library module load against this
# image's libraries, and so does every compiled module of the virtualenv (each
# package of it holding a shared object). The application itself is checked by
# serving: its import reads the settings, which a deployment completes.
RUN set -eu; \
    python3 -c 'import sys; assert sys.version_info[:3] >= (3, 14, 10), sys.version'; \
    python3 -c 'import ssl, hashlib, sqlite3, ctypes, lzma, bz2, zlib, _decimal, _json, pyexpat, readline, uuid'; \
    /usr/local/searxng/.venv/bin/python -c 'import _cffi_backend, curl_cffi, granian, lxml.etree, markupsafe, msgspec, pydantic_core, setproctitle, yaml'

# The settings live outside /etc/searxng, which upstream declares a VOLUME: Docker
# fills an anonymous volume from the image once, and a recreated container keeps
# it, so a file there would stay the first install's across every upgrade. The
# entrypoint's own settings.yml in that volume is never read.
COPY settings.yml /usr/local/searxng/ssai-settings.yml
ENV SEARXNG_SETTINGS_PATH=/usr/local/searxng/ssai-settings.yml
