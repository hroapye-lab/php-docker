# PHP 7.4 compatibility patches

These patches adapt the pinned PHP source tree to the newer toolchains in
Alpine 3.24 and Debian 12. They do not change the PHP version.

- `0001-libxml2-2.12-const-error-handler.patch`: accepts the const-qualified
  error callback used by libxml2 2.12 and newer. The implementation follows
  the compatibility change used by PHP 8.1.
- `0002-openssl-3.5-sslv23-padding.patch`: registers
  `OPENSSL_SSLV23_PADDING` only when OpenSSL still defines
  `RSA_SSLV23_PADDING`.
- `0003-musl-fopencookie-seek-signature.patch`: uses the pointer-based
  `fopencookie` seek callback required by current musl while preserving the
  glibc path.
- `0004-ext-xml-libxml2-2.13-entity-handler.patch`: backports PHP commit
  `67259e451d5d58b4842776c5696a66d74e157609` to stop libxml2 2.13 from
  duplicating entity character data and corrupting PEAR XML.
The Dockerfiles also compile as GNU C11 and downgrade two GCC 14+ warnings
that became hard errors for older C code:
`-Wno-error=incompatible-pointer-types` and
`-Wno-error=implicit-function-declaration`.

The Debian 12 Dockerfiles normalize library paths before `dpkg-query` so
that the `/lib` to `/usr/lib` merge does not cause runtime libraries such as
`libargon2` to be removed during build-dependency cleanup.

Apply the patches from the extracted PHP source root:

```sh
for patch in /tmp/php-patches/*.patch; do
    patch -p1 < "$patch"
done
```
