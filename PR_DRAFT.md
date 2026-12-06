# Draft PR (delete this file before opening the PR)

## Title

upgrade to trixie

## Body

### Problem

The current `hitch:1.8.0` image is built on `debian:bookworm-slim` and links
`libssl3` 3.0.x (`3.0.22-1~deb12u2`). OpenSSL 3.0 has no post-quantum key
exchange, so hitch cannot negotiate `X25519MLKEM768`. Setting
`ecdh-curve = "X25519MLKEM768:X25519"` doesn't help: OpenSSL 3.0 rejects the
group list. hitch logs `Configuring ecdh curves ... failed` and keeps
OpenSSL's defaults.

Debian trixie ships OpenSSL 3.5. It supports `X25519MLKEM768` and puts it first
in its default group list.

### Evidence

- pqstatus: https://getpqstatus.github.io/pqstatus/#/p/hitch reports that
  `hitch:1.8.0` links bookworm's `libssl3 3.0.22-1~deb12u2` and does not offer
  a post-quantum hybrid key exchange.
- Bookworm has left regular security support. Debian handed security support
  for bookworm to the LTS team in July 2026 (announcement dated 12 July 2026:
  https://www.debian.org/News/2026/20260712; the release page says full
  support lasted "until July 11th, 2026"). LTS runs until 30 June 2028 and
  doesn't cover every package.

### Change

One line, the same scope as the bookworm upgrade (fa19f55):

```diff
-FROM debian:bookworm-slim
+FROM debian:trixie-slim
```

No other files change. `SRCVER`, `PKGVER`, `PKGCOMMIT` and `SHASUM` stay the
same. `ARG DISTVER=bullseye` also stays as it is, as in the bookworm upgrade.
It only fills the distribution field of the generated `debian/changelog`, so it
is cosmetic. It could be set to `trixie` here or in a follow-up if preferred.

### Is PQ key exchange on by default?

Yes. When `ecdh-curve` is not set (and the stock `/etc/hitch/hitch.conf`
doesn't set it), hitch 1.8.0 leaves the group list alone:
`init_ecdh()` in `src/hitch.c` (lines 336-359 at tag `1.8.0`) only calls
`SSL_CTX_set_ecdh_auto(ctx, 1)` when `ecdh_curve == NULL` or `"auto"`. Its own
comment says this is a no-op on OpenSSL >= 1.1. It calls
`SSL_CTX_set1_curves_list()` only for an explicit `ecdh-curve`. `ECDH_CURVE`
defaults to NULL (`config_new()` uses `calloc`). So with OpenSSL 3.5's default
groups, the image negotiates `X25519MLKEM768` with clients that offer it, and
falls back to X25519 and the other classical groups for everyone else. Users
who set `ecdh-curve` explicitly need to add `X25519MLKEM768` to their list to
get it.

### Existing tags

The tags stay the same (`1`, `1.8`, `1.8.0`, `1.8.0-1`, `latest`), as in the
bookworm upgrade. The same hitch version and package revision are rebuilt on
the new base. `populate.sh` needs no change (its `GitCommit` comes from git).

### Compatibility notes

- hitch's version and config format are unchanged. The default config still
  works as before.
- TLS: OpenSSL 3.5 keeps the same TLS 1.2/1.3 defaults as 3.0. Clients that
  don't support ML-KEM negotiate X25519 as before. A PQ hybrid ClientHello key
  share is about 1.2 kB larger, which matters only for middleboxes that can't
  handle large ClientHellos. The client sends it, so this is mostly a
  client-side concern.
- Architectures: no change (`amd64, arm32v7, arm64v8, i386`). All four are
  still published for `debian:trixie-slim`.
- Build: the package is still built from `varnish/pkg-hitch@f12ab79` with
  `mk-build-deps`. Its build deps (debhelper, libev-dev, libssl-dev, lsof,
  python3-docutils, pkg-config, flex, bison) are all expected in trixie.
  `pkg-config` is now a transitional package provided by `pkgconf`.
  `debian/compat` is 10, which trixie's debhelper 13 still supports. hitch's
  configure only adds `-Werror` with `--enable-warnings`, which is off by
  default.

### Testing

- `./populate.sh check` (the CI "ARGS alignment" step) passes.
- hitch 1.8.0 (git tag `1.8.0`) compiles cleanly with
  `-Werror=implicit-function-declaration -Werror=implicit-int
  -Werror=int-conversion -Werror=incompatible-pointer-types`, which are the
  diagnostics GCC 14 (trixie) turns into errors by default. This was a local
  approximation using GCC 13 and OpenSSL 3.0 headers, not a trixie build.
- Full image build and official-images tests: fork CI (GitHub Actions,
  `.github/workflows/ci.yml`) on branch `trixie`, see
  https://github.com/vanajaygit/docker-hitch/actions?query=branch%3Atrixie.
  Run https://github.com/vanajaygit/docker-hitch/actions/runs/47628077015
  passed: "Check ARGS alignment", "Generate Jobs" and the bashbrew
  build + official-images test job all succeeded. That job builds amd64 only.
  The arm32v7, arm64v8 and i386 builds happen on the official-images
  infrastructure.
- Not yet done: a live handshake check, e.g.
  `openssl s_client -groups X25519MLKEM768 -connect localhost:443` against the
  new image (needs Docker and an OpenSSL >= 3.5 client), to confirm the
  negotiated group is `X25519MLKEM768`.
