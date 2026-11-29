# Legacy PHP Toolchain Compatibility

Use this reference when an older PHP release is built against newer Alpine,
Debian, GCC, libxml2, OpenSSL, ICU, or musl packages.

## Inputs and Source Shape

Prefer the exact release tarball when it is sufficient. Prefer a Git commit
archive when a required security patch exists only on a branch.

A Git archive usually omits generated build files:

```dockerfile
RUN ./buildconf --force
```

Required tools commonly include `autoconf`, `bison`, `re2c`, and `patch`.
Pin the archive with its download URL and SHA256.

## Compatibility Patch Pattern

Keep each source compatibility change in a separately reviewable patch:

```text
0001-libxml2-const-error-handler.patch
0002-openssl-removed-constant.patch
0003-musl-fopencookie-seek.patch
0004-ext-xml-libxml213-entity-handler.patch
```

### Create the patch

Start from two pristine copies of the same extracted source tree. Modify only
one logical compatibility point in the working copy. Generate one patch per
logical change:

```sh
diff -u \
  --label a/ext/xml/compat.c \
  --label b/ext/xml/compat.c \
  /tmp/php-src-pristine/ext/xml/compat.c \
  /tmp/php-src-working/ext/xml/compat.c \
  > patches/0004-ext-xml-libxml213-entity-handler.patch
```

`diff` exits with status 1 when differences exist; treat that as success for
patch generation. Use repository-relative `a/...` and `b/...` labels so
`patch -p1` applies correctly.

Do not hand-edit unified-diff hunk counts. If a patch must be revised,
regenerate it from the pristine and final files.

### Validate the patch

Validate against a fresh source extraction before adding it to the build:

```sh
tmp_src="$(mktemp -d)"
tar -xzf /tmp/php-src.tar.gz -C "$tmp_src" --strip-components=1
cd "$tmp_src"
patch -p1 --dry-run < /path/to/patches/0004-ext-xml-libxml213-entity-handler.patch
```

The dry run must succeed without skipped hunks or fuzz. Then validate the full
sorted patch set on another pristine extraction:

```sh
for patch_file in patches/*.patch; do
    patch -p1 --dry-run < "$patch_file"
done
```

After dry-run validation, apply the full set and inspect the affected source.
Record the upstream commit or rationale beside the patch files.

Apply patches from the extracted PHP source root before `buildconf`:

```sh
for patch in /tmp/php-patches/*.patch; do
    patch -p1 < "$patch"
done
```

Validate every patch against a fresh source extraction. Avoid long inline
`awk` or `sed` programs that hide multiple changes.

## Alpine and musl

### Newer C semantics

Use GNU C11 when a newer compiler changes old C declarations:

```text
-std=gnu11
```

For EOL PHP source, narrowly demote new compiler errors when appropriate:

```text
-Wno-error=incompatible-pointer-types
-Wno-error=implicit-function-declaration
```

### fopencookie

Current musl may require the seek callback to use a pointer-based position.
Backport the pointer-based callback condition used by later PHP releases. Keep
the glibc branch intact.

## libxml2

Newer libxml2 may:

- add `const` to error callback parameters;
- remove or deprecate parser internals;
- change entity handling in PHP's `ext/xml`.

Fix compile-time callback signatures conditionally, usually with
`LIBXML_VERSION`.

PHP 7.4 and older can duplicate entity character data with libxml2 2.13.
Symptoms include malformed PEAR `package.xml`, for example:

```text
Invalid tag order in <dependencies>, found <_content>
```

Backport PHP commit `67259e451d5d58b4842776c5696a66d74e157609`, which changes
`ext/xml/compat.c` to emit entity data only while the parser is in
`XML_PARSER_CONTENT`.

Do not assume PEAR version pinning fixes this. The parser behavior belongs to
PHP's XML extension.

## OpenSSL

Newer OpenSSL can remove constants used by old PHP code. Guard optional symbol
registration:

```c
#ifdef OPTIONAL_OPENSSL_CONSTANT
    register_constant(...);
#endif
```

Keep OpenSSL 3 deprecation warnings separate from hard errors.

## ICU

ICU 78 headers require C++17. Older PHP `intl` builds may default to an older
C++ standard. Set C++17 for extension compilation:

```dockerfile
RUN CXXFLAGS="-std=gnu++17" docker-php-ext-install ... intl ...
```

The same applies when using `install-php-extensions`. Do not repeat the last
error before checking C++ standard diagnostics.

## Debian 12 Runtime Libraries

Debian 12 merges `/lib` into `/usr/lib`. Old Dockerfile templates that use
`dpkg-query --search` on `ldd` output can fail to retain runtime packages and
later purge them.

Normalize discovered libraries before querying packages:

```sh
find /usr/local -type f -executable -exec ldd '{}' ';' \
  | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' \
  | sort -u \
  | xargs -rt dpkg-query --search \
  | awk 'sub(":$", "", $1) { print $1 }' \
  | sort -u \
  | xargs -r apt-mark manual
```

Verify shared libraries with `ldd /usr/local/bin/php` after cleanup.

## PEAR

Treat PEAR output as a symptom, not automatically as the faulty component.
Most wasted time comes from changing PEAR versions while the real failure is in
the downloader or PHP's XML extension.

### Decision tree

1. Capture the exact failing stage and file path. For example, distinguish
   "could not fetch PHAR" from "could not parse package.xml".
2. Verify the download.
   - Confirm the response body is a real PHAR, not an HTML error page.
   - Check file size and SHA256 when a stable source exists.
   - Test with the same client used by the build.
   - If BusyBox `wget` returns `502` but `curl` or GNU `wget` returns the real
     file through the same proxy, replace only the downloader at the existing
     step.
3. Verify whether PEAR itself is involved.
   - Run the same PHAR in a known-good PHP 7.4 image or clean prefix.
   - If it succeeds there, do not downgrade PEAR; the failure is in the current
     PHP build or environment.
4. Verify PHP's XML parser before changing PEAR.
   - Run a minimal `xml_parser_create()` test containing an attribute with
     `&apos;`, an internal entity, and CDATA.
   - PEAR errors such as `Invalid tag order ... found <_content>` can be caused
     by duplicated entity text from PHP `ext/xml` with libxml2 2.13.
   - Apply the PHP `ext/xml/compat.c` fix and repeat the PEAR install.
5. Only after download and XML parsing pass should you consider PEAR or bundled
   package versions. Pin a version only when the same PHAR works on a known-good
   PHP environment but the selected PEAR package is proven incompatible.
6. Only as a last resort, and with explicit user acceptance, replace the PEAR
   runtime from a prebuilt image.

### Stop conditions

- Do not change `install-pear-nozlib.phar` URL or PEAR version while the
  downloader has not produced a verified file.
- Do not move PEAR download or install steps to avoid a network failure.
- Do not conclude that a compile-time libxml error-callback patch explains a
  runtime PEAR XML failure.
- Do not accept "PEAR version pin" as a root cause until the minimal XML test
  and known-good PHP comparison pass.
- Do not copy `/usr/local/lib/php` or `pecl` from another image before proving
  that PEAR itself, rather than PHP/libxml2, is faulty.

The successful sequence in the PHP 7.4/libxml2 2.13 case was: GNU `wget`,
verified PHAR download, backport PHP commit
`67259e451d5d58b4842776c5696a66d74e157609` in `ext/xml`, then let the original
PEAR version install normally.

## Verification

For each variant:

```sh
php -v
php -m
php --ini
phpize --version
pear version
pecl version
```

For FPM images:

```sh
php-fpm -t
timeout 6 php-fpm -F
```

Check that startup reaches:

```text
fpm is running, pid 1
ready to handle connections
```

When the final image runs as non-root, verify `www-data` exists and FPM can
start without writing protected paths.

## Reporting

Report:

- source commit/tag and SHA256;
- base image and variant;
- each compatibility patch and why it exists;
- cache observations;
- exact image ID, size, and verification output;
- any test that could not run because Docker or registry access was absent.

Do not describe repeated rebuilds as successful cache reuse unless the build
log shows `CACHED` for the relevant layer.
