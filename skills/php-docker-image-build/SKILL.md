---
name: php-docker-image-build
description: Build, revive, or debug PHP Docker base images when PHP source, a base OS, compiler, libxml2, OpenSSL, ICU, PEAR, Composer, or the Docker environment changes. Use for PHP CLI/FPM/ZTS image recipes and compatibility patches; exclude business application Dockerfiles and deployment-specific application layout.
---

# PHP Docker Image Build

Build the PHP image first. Keep application paths, framework layout, and
deployment policy outside this workflow.

## Establish the Contract

Record these values before changing files:

- Exact PHP version label and source identity: release tarball or immutable Git
  commit SHA.
- Source archive SHA256 and whether it contains generated files such as
  `configure`.
- Base OS tag and image variant: CLI, FPM, or ZTS.
- Whether the image must include PEAR/PECL and which PHP extensions must exist.
- Whether Docker must remain within the current build cache.

Do not infer that a custom directory version exists upstream. For a custom
patch label such as `7.4.34`, the source may still identify itself as
`7.4.34-dev`; do not change PHP's internal version unless explicitly requested.

## Preserve Build Cache

Treat Dockerfile command order as part of the interface.

- Do not move source download, dependency installation, configure, make, or
  install steps just to add a workaround.
- Prefer a source patch, build-dependency addition, environment variable, or
  same-position command change over reordering.
- A failed monolithic `RUN` is not a cached build layer. Do not claim its
  compilation artifacts are reusable.
- If repeated compile failures are expected, use a BuildKit cache mount or a
  builder stage deliberately. Do not introduce either as a silent workaround.
- Inspect `CACHED` lines in `--progress=plain` output before diagnosing speed.

## Handle Proxy Layers Separately

There are three independent proxy paths:

1. Docker daemon registry pulls.
2. BuildKit metadata and `COPY --from=<image>` resolution.
3. Network commands inside build containers, such as `curl`, `wget`, `apk`,
   `apt`, Composer, and PECL.

Test each layer. BuildKit metadata may bypass a daemon proxy; pre-pull base and
utility images with `docker pull`, then build without `--pull`.

Pass `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` as build arguments for commands
that run inside container layers.

For HTTPS downloads from Alpine, verify BusyBox `wget` separately from `curl`.
If BusyBox `wget` returns a stable `502 Bad Gateway` while `curl` succeeds
through the same proxy, install Alpine's GNU `wget` package and keep the
original download step in place.

## Triage by Root Cause

Resolve the first hard compiler or runtime error, not the final wrapper error.

- Missing `configure`: a Git archive is not a release tarball. Run
  `./buildconf --force`; install `bison` when parser generation is required.
- Legacy source versus newer C defaults: prefer `-std=gnu11` over local C
  rewrites when the source predates the compiler's new default semantics.
- New library signatures: backport the smallest upstream compatibility change,
  conditional on the library version.
- Removed library constants: guard their registration with `#ifdef`.
- PEAR XML failures: investigate PHP's XML/libxml compatibility before pinning
  PEAR. Follow the PEAR decision tree in the compatibility reference and do not
  change PEAR version or runtime before download and XML parsing are proven.
- ICU 78 build failures: set C++17 for `intl` rather than changing ICU headers.
- Debian runtime-library purge: normalize `/lib` paths before `dpkg-query`.

## Known Diagnostic Traps

- Do not infer that a custom version label exists upstream. Verify the source
  commit and what its generated version string actually reports.
- Do not treat a compile-time signature fix as an explanation for a runtime XML
  or parser failure. Trace the failing subsystem separately.
- Do not assume pinning PEAR, downgrading a package, or copying a prebuilt
  runtime fixes the issue. Prove the faulty component first.
- Do not diagnose `502`, DNS, or proxy failures from one client. Reproduce with
  the same client used by the build and compare with `curl` or GNU `wget`.
- Do not reorder Dockerfile steps to avoid a download problem. Fix the downloader
  or supply the missing input at the existing step.
- Do not claim build-cache reuse without `CACHED` evidence. A failed monolithic
  `RUN` does not publish a reusable successful layer.
- Do not label framework paths, missing application extensions, or deployment
  layout as PHP base-image defects. Separate project adaptation from image
  compatibility.
- Do not hand-write or patch unified-diff hunk counts. Generate from pristine
  and final files and require a clean dry run.

## Patch Discipline

Keep each compatibility change in a separate numbered patch under `patches/`.
Apply patches before `buildconf`; validate each against a clean source
extraction. Do not embed multiple source rewrites in long inline `awk` programs.

Create patches from pristine and modified source trees with `diff -u`, not by
hand-writing hunk headers. Require `patch -p1 --dry-run` to succeed without
fuzz before rebuilding. The exact generation and validation commands are in
the compatibility reference.

Fix the parser library or extension behavior when evidence points there. Do not
replace PEAR/PHP runtime trees from a prebuilt image unless the user explicitly
accepts the coupling.

## Verification

For every variant:

```sh
php -v
php -m
php --ini
phpize --version
pear version
pecl version
```

For FPM, also run `php-fpm -t` and start it long enough to reach:

```text
fpm is running, pid 1
ready to handle connections
```

If the image uses non-root FPM, verify `www-data` exists and the process can
start without writing protected pid, run, or log paths.

Report source identity, base image, patch reasons, actual `CACHED` observations,
test output, and any verification blocked by Docker or registry access.

For detailed failure signatures and patch examples, read
[references/legacy-toolchain-compatibility.md](references/legacy-toolchain-compatibility.md).
