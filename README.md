# cujo-ai-verify-hq

Prebuilt `hq` binaries for Linux.

`hq` is the HTTP/3 sample client of Meta's [proxygen](https://github.com/facebook/proxygen), running on
Meta's QUIC implementation [mvfst](https://github.com/facebook/mvfst). Unlike other QUIC clients, it can
connect with Facebook's own QUIC versions (`0xfaceb002`-`0xfaceb015`).

The binaries are built from the upstream sources at the release tag with proxygen's own build tooling,
which applies two small patches to Boost and c-ares (see [THIRD-PARTY-LICENSES](THIRD-PARTY-LICENSES)).
This project is not affiliated with or endorsed by Meta.

## Releases

Each release is tagged with the proxygen tag it was built from, e.g. `v2026.11.30.00`, and has:

| Asset | Contents |
|---|---|
| `hq-aarch64.tar.gz` | `hq` for 64-bit ARM Linux |
| `hq-x86_64.tar.gz` | `hq` for x86-64 Linux |
| `SHA256SUMS` | SHA-256 checksums of both archives |

Each archive unpacks to:

```
hq/
├── hq                      stripped hq binary
├── lib/                    shared libraries hq needs that the base system may lack
├── licenses/               full licence texts of every third-party component
└── THIRD-PARTY-LICENSES    list of components, versions and licences
```

## Requirements

Linux with glibc 2.36 or newer and libstdc++ from GCC 12 or newer, plus libgcc_s, libatomic,
OpenSSL 3 (libssl, libcrypto) and zlib. On Debian 12 (bookworm) or newer, install `libssl3` and
`libatomic1`; the rest is part of the base system.

## Usage

Download the archive for the machine's architecture, verify it against `SHA256SUMS` and unpack it:

```sh
tar -C /opt -xzf hq-$(uname -m).tar.gz
/opt/hq/hq -mode client -host www.facebook.com -port 443 -httpversion 3 -quic_version 4207849474 -logdir /dev/null
```

`4207849474` is `0xfaceb002`. `hq` finds its bundled libraries through a relative library path, so the
`hq/` directory can be unpacked anywhere.

## Licences

The files in this repository are licensed under the MIT licence, see [LICENSE](LICENSE).

The released binaries contain third-party software under its own licences. See
[THIRD-PARTY-LICENSES](THIRD-PARTY-LICENSES) and the [licenses](licenses) directory; each release
archive carries the same files.
