# 3.8-updated/Dockerfile
# Multi-arch Dockerfile for CRUX 3.8 Updated

# No --platform here: this is the final stage, so it must be based on the
# target platform image, not on the build host one
FROM docker.io/sepen/crux-multiarch:3.8

# Enable buildkit args for multi-arch builds
#
# These args are set automatically by docker buildx
# when using `docker buildx build --platform ...`
# See https://docs.docker.com/engine/reference/commandline/buildx_build/#set-build-args
# for more details.
#
# TARGETOS: e.g linux, windows, etc
# TARGETARCH: e.g. amd64, arm64, arm, etc
# TARGETVARIANT: e.g. v7 for arm32v7
# TARGETPLATFORM: e.g. linux/amd64, linux/arm64, etc
ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT
ARG TARGETPLATFORM

# Version string to embed in the crux script
# Set this at build time with --build-arg if desired
# e.g. --build-arg VERSION_STRING="3.8-20251010"
# Default (empty): "3.8-updated (<build date as YYYYMMDD>)"
ARG VERSION_STRING=""

# Install cpk from sepen's crux ports repository
RUN \
  cd /etc/ports && \
  curl -sS -L -O https://raw.githubusercontent.com/sepen/crux-ports-sepen/main/sepen.httpup && \
  ports -u sepen && \
  cd /usr/ports/sepen/cpk && \
    pkgmk -d -im -is && \
    ( pkgadd cpk*.pkg.tar.* || true )

# COPY configuration files
COPY files/ /files
RUN if [ ${TARGETARCH} = "amd64" ]; then \
      echo "Applying x86_64 configuration"; \
      cp /files/x86_64/*.conf /etc/; \
    elif [ ${TARGETARCH} = "386" ]; then \
      echo "Applying i686 configuration"; \
      cp /files/i686/*.conf /etc/; \
    elif [ ${TARGETARCH} = "arm64" ]; then \
      echo "Applying arm64 configuration"; \
      cp /files/arm64/*.conf /etc/; \
    elif [ ${TARGETARCH} = "arm" ] && [ ${TARGETVARIANT} = "v7" ]; then \
      echo "Applying armhf configuration"; \
      cp /files/armhf/*.conf /etc/; \
    else \
      echo "No specific configuration for ${TARGETARCH}${TARGETVARIANT}, skipping"; \
    fi

# Upgrade system with packages from upstream repository
# Remove Python bytecode caches that no package owns: pkgadd refuses to
# overwrite them when a newer package ships the same file (the i686 rootfs
# has one in _distutils_hack that blocks python3-setuptools)
RUN \
  find /usr/lib/python3* -name '*.pyc' | sed 's|^/||' | sort > /tmp/pyc-disk && \
  { grep '\.pyc$' /var/lib/pkg/db || true; } | sort -u > /tmp/pyc-owned && \
  comm -23 /tmp/pyc-disk /tmp/pyc-owned | sed 's|^|/|' > /tmp/pyc-orphans && \
  echo "Removing $(wc -l < /tmp/pyc-orphans) orphan .pyc file(s)" && \
  cat /tmp/pyc-orphans && \
  xargs -r rm -f < /tmp/pyc-orphans && \
  rm -f /tmp/pyc-disk /tmp/pyc-owned /tmp/pyc-orphans

# cpk reports a package it could not install but still exits 0, so check
# its output too: a partly upgraded image must not be published
RUN \
  cpk update || exit 1 ; \
  cpk upgrade > /tmp/cpk-upgrade.log 2>&1 ; \
  rc=$? ; \
  cat /tmp/cpk-upgrade.log ; \
  if [ $rc -ne 0 ] || grep -q 'Failed to install' /tmp/cpk-upgrade.log; then \
    echo "ERROR: cpk upgrade failed (exit $rc); packages not installed:" ; \
    awk '/==> Upgrading package/ { pkg = $NF } /Failed to install/ { print "  " pkg }' \
      /tmp/cpk-upgrade.log ; \
    exit 1 ; \
  fi ; \
  rm -f /tmp/cpk-upgrade.log

RUN \
  VERSION_STRING="${VERSION_STRING:-3.8-updated ($(date +%Y%m%d))}" && \
  sed -e "s|3\.8\"\$|${VERSION_STRING}\"|" -i /usr/bin/crux && \
  grep -qF "${VERSION_STRING}" /usr/bin/crux

# Cleanup
RUN \
  rm -rf /var/lib/cpk/* && \
  rm -rf /etc/ports/sepen.httpup && \
  rm -rf /usr/ports/*

# Default command
CMD /usr/bin/crux