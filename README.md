# PHP 7.4.34 images

PHP source is pinned to commit
`712e60f9edfd03f0960fc4fc3c2c375f42b90aa2`, which contains the fixes for
CVE-2026-109618 and CVE-2026-109619.

The build backports PHP's ext/xml fix for libxml2 2.13 entity handling, which
is required for PEAR's XML parser to operate correctly on current Alpine.

Available build targets:

- `alpine/{cli,fpm,zts}` with `alpine:3.24`
- `debian/{cli,fpm,zts}` with `debian:12-slim`

Build each variant from its own directory and pass the shared `patches/`
directory as a named build context:

```sh
cd /opt/php/7.4.34/alpine/fpm
docker buildx build \
    --load \
    --build-context patches=../../patches \
    -t php:7.4.34-fpm-alpine \
    .

cd /opt/php/7.4.34/debian/fpm
docker buildx build \
    --load \
    --build-context patches=../../patches \
    -t php:7.4.34-fpm-bookworm \
    .
```

Replace `fpm` with `cli` or `zts` for the other variants. Build-time network
access can be routed through a proxy with the standard Docker proxy build
arguments.

See `patches/README.md` for the compatibility patch rationale.
