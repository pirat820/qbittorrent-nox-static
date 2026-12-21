# qBittorrent-nox Static Builds — maintainer handoff

## 1. Scope and base

[Draft PR #1](https://github.com/pirat820/qbittorrent-nox-static/pull/1) targets `master`. The reviewed source base is `83e656d0f8282a3beccde6594df73f863323945d`; read the live PR head from GitHub before changing anything. This public fork builds the Linux executable. It is not the TorrentFlow WebUI and does not contain device-specific deployment settings.

## 2. Choose a target, build and verify

1. **Identify the target, not the build host.** Use `uname -m` as a starting point. When available, run `file` and `readelf -h` against the known-good target executable and compare ELF class, byte order, machine and ABI. In particular, `mips` and little-endian `mipsel` are different; do not infer ABI or byte order from a device label. Do not copy target configuration into the public repository.
2. **Build in a disposable Linux container, not on the target device.** Use a clean checkout pinned to the reviewed SHA. Prepare the required toolchain and dependencies using the [script guide](src/content/docs/script-usage.mdx) and [flag reference](src/content/docs/build-help.mdx); do not reuse an unknown `.qbt_env`. `bash ./qbt-nox-static.bash -h` lists the options. For a prepared native Linux build use `bash ./qbt-nox-static.bash all`. For cross-builds add `-ma <target>` with a supported target and matching toolchain. For the fork's historical MIPS example, follow the [pinned CI build recipe](../.github/workflows/ci-alpine-build.yml): Alpine, `mipsel`, qBittorrent `release-5.2.4`, libtorrent 2.0, mold disabled. Do not run `install` or `qi.bash` on a live device as part of this check. Record the source SHA, target, toolchain and actual dependency versions.
3. **Check the artifact before considering installation.** With the default build directory, inspect `qbt-build/completed/qbittorrent-nox` with `file` and `readelf -h`. On an isolated compatible Linux host or correctly configured emulator, run the exact file with `--version`; do not start WebUI or load a real profile. Record `sha256sum` of the same bytes and compare it with a trusted SHA‑256 when copying or consuming a published artifact. A freshly computed hash is an identifier, not proof of authenticity or target compatibility.

## 3. Evidence and limits

[Historical CI #38708016878](https://github.com/pirat820/qbittorrent-nox-static/actions/runs/38708016878) on the reviewed base successfully built and archived the `mipsel` / libtorrent 2.0 candidate; the release job was skipped. This is a CI artifact, not a fork release. The fork has no published GitHub Release at the time of this check. Upstream releases linked from [README](../README.md) are not fork releases. New builds or Actions were not run for this documentation change; target-device launch and rollback are NOT_TESTED.

## 4. Rollback

Before any separately approved replacement, retain the previous known-good executable and its trusted hash, preserve configuration and data separately, and test the rollback in isolation. If architecture, version, hash or a launch check fails, keep the old binary. In an approved maintenance window, stop only the intended service, restore the verified old binary with its original ownership and permissions, verify its hash/version, then restart and check that service. Do not overwrite or migrate application data as part of binary rollback. Keep device paths, service names, settings and logs private.

Documentation only: keep `master` unchanged pending review. Preserve upstream scripts and workflows; no tags, releases or deployment under this PR.
