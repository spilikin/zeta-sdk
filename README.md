# zeta-sdk

Personal-fork mirror of the [ZETA Client SDK](https://github.com/gematik/zeta-sdk) used to host prebuilt release archives for downstream-binding testing before changes land on the official gematik repo.

This repository exists as the release-host for native SDK artefacts consumed by language bindings such as [`spilikin/zeta-client-go`](https://github.com/spilikin/zeta-client-go) during pre-launch validation.

## Releases

Each release tag (`v0.0.1`, `v0.0.2`, …) ships per-target tarballs as release assets:

```
libzeta_sdk-darwin-arm64-<version>.tar.gz
libzeta_sdk-linux-amd64-<version>.tar.gz       (when available)
libzeta_sdk-windows-amd64-<version>.tar.gz
```

Each tarball contains the static archive (`libzeta_sdk.a`), the generated C header (`libzeta_sdk_api.h`), and (on Windows) the dependency archives needed for static linking. Layout matches what cgo / equivalent FFI tooling expects to find in per-target subdirectories after extraction.

## Source

The SDK source lives upstream at [gematik/zeta-sdk](https://github.com/gematik/zeta-sdk). This fork is build-and-publish-only; no source changes live here.
