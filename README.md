# docling-rs-release

Prebuilt linux x86_64 `docling-rs` CLI binary and `docling-ffi` library for
[docling-project/docling.rs](https://github.com/docling-project/docling.rs) v2.51.4.

This repository holds no source. Its one workflow, `cli-binaries.yml`, is the
upstream workflow of the same name at the source commit below. It checks out
upstream at that exact commit, fails unless the checked-out tree matches, builds
on GitHub-hosted runners and attaches the archives and a `SHA256SUMS` file to
the release here.

| | |
|---|---|
| upstream | docling-project/docling.rs |
| source commit | `1f182eaa67c7b35fbd2904231ea043a4ea2160c0` (upstream tag v2.51.4) |
| source tree | `b1c24d9210e218f9e93c5e70950a13bb83720f2e` |

The `v2.51.4` tag in this repository points at this repository's own commit,
not at the source commit. The source commit and tree above are what the
binaries are built from, and the job log of each release run prints both.

Changes from the upstream workflow: the checkout names upstream and the pinned
commit, a step asserts the source tree, the build matrix keeps only
linux x86_64, and the upload step writes `SHA256SUMS`.

Licensed MIT, as upstream; see `LICENSE`.
