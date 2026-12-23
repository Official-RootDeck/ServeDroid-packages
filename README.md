# ServeDroid Packages

A curated ARM64 package manifest for server workloads in ServeDroid.

## Overview

This repository provides a filtered package index derived from the Termux main repository. It focuses on packages commonly required to run backend applications, databases, web servers, secure remote access, networking utilities, and supporting system tools on Android.

| Property | Value |
| --- | --- |
| Architecture | `aarch64` |
| Android ABI | `arm64-v8a` |
| Package format | `.deb` |
| Upstream | [Termux main](https://packages.termux.dev/apt/termux-main/) |
| Manifest | [`packages.json`](./packages.json) |
| Package records | 97 (including dependencies) |

## Included software

The manifest contains the following direct-use package groups. Required runtime dependencies are also retained.

### Python and application runtimes

- `python`, `python-pip`
- `python-cryptography`, `python-bcrypt`, `python-psutil`
- `uv`

Python application frameworks and application-level libraries can be installed with pip or uv when needed.

### Databases and storage

- `postgresql`
- `sqlite`
- `redis`

### Web servers

- `nginx`
- `caddy`

Choose the web server required by the deployment; both are included in the manifest.

### Networking and security

- `curl`, `wget`
- `openssl`, `openssl-tool`, `ca-certificates`
- `openssh`
- `dnsutils`, `netcat-openbsd`, `socat`, `iproute2`

### Source control and file transfer

- `git`
- `rsync`
- `jq`

### System and archive utilities

- `procps`, `coreutils`, `findutils`
- `grep`, `sed`, `gawk`, `which`
- `tar`, `gzip`, `xz-utils`, `unzip`, `zip`

### Build support

- `make`
- `pkg-config`

These tools support common build and installation workflows. Additional compilers or development libraries should be added only when a workload requires them.

## Manifest format

`packages.json` is the machine-readable source of truth. It contains:

- Repository metadata, including upstream source and target architecture.
- Package identifiers, names, versions, descriptions, and dependencies.
- Artifact download URLs, package formats, file sizes, and SHA-256 checksums.
- Architecture and ABI information for each artifact.

Consumers should resolve dependencies from the manifest and verify each downloaded artifact against its recorded SHA-256 checksum before installation.

## Platform compatibility

**This is a Termux/Android package manifest, not a Debian or Ubuntu repository.**

The packages target Android's Bionic userspace and the `aarch64` / `arm64-v8a` architecture. They are intended for a compatible Termux-style environment. They must not be treated as ordinary Debian ARM64 packages or installed into a Debian/proot root filesystem using Debian's package manager.

The current manifest is ARM64-only. Other Android ABIs require a separately generated and validated package index.

## Upstream and package integrity

Package metadata and artifacts originate from the Termux main repository:

- Upstream repository: https://packages.termux.dev/apt/termux-main/
- Upstream package index: https://packages.termux.dev/apt/termux-main/dists/stable/main/binary-aarch64/Packages.gz

Artifact URLs and checksums are preserved from the upstream package metadata. Always verify checksums during download and installation.

## Scope

This repository is intentionally focused on server and development workflows. Desktop applications, games, media tools, and unrelated packages are excluded from the curated manifest.

The package list is a curated subset, not a replacement for the complete Termux repository. If a new service or workload is introduced, add its required packages and full dependency closure rather than adding unrelated packages.

## License

The original repository materials, including the curated package manifest structure, selection, and documentation, are licensed under the GNU General Public License v3.0 (GPL-3.0). See [`LICENSE`](./LICENSE) for the complete license text.

The packages listed in the manifest are third-party software. Their source code, binaries, names, and associated copyrights remain subject to their respective upstream licenses and terms. This repository does not relicense those third-party packages under GPL-3.0.

Package metadata and artifacts are sourced from the Termux project. Refer to each package's upstream project and license for applicable terms.
