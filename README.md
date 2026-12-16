# Owl registries

This directory contains local registry fixtures used while implementing and
testing Owl dependency resolution. It is not an installed registry and it is
not copied into `~/.owl/libs` automatically.

`mor/` is the Mire Official Registry fixture. Its index contains catalog
entries for Kioto, Mire and SDL, plus simulated SQLite and WASM entries. A
catalog-only entry is intentionally not installable: it has no archive hash
or signature yet. `owl export` must produce `publish.toml`, an archive, the
at least one SHA-256/SHA-512 hash and an Ed25519 signature before Owl accepts
it. If both hashes are present, Owl verifies both; the registry value remains
authoritative over publish metadata.

The registry format is directory-based so the index, package versions and
signatures can be updated independently without rewriting one large file.

## This is not the published registry

The packages of the ecosystem are installed from the registry that
[mire-lang/libs](https://github.com/mire-lang/libs) publishes: its `reg/`
directory holds the index, the signature and the document that names the
key. That is the registry a client adds with `owl reg add` and syncs with
`owl reg sync`, and it is the one the installations are tested against.

The fixture of this repository is the older format of the protocol — a
`[[package]]` entry with a `status`, a `repository` and a `commit` — and
the current Owl reads the newer one, the `[[packages]]` entry with a
`method`, a `repo`, a `ref` and an `install_path`. The fixture is kept for
the tests of the resolution of the dependencies, and its index is signed
with the key of the organization, the same key the published registry uses.
The key is in `registry.json`, under `public-key-raw`, and it verifies the
signature of `mor/index.toml` in `mor/index.sig`.

