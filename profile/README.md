# Moto E5 Play Go `<pettyl>` Work

> 🌐 **Lee este perfil en español:** [README.es.md](https://github.com/Moto-E5-Play-GO-pettyl/.github/blob/main/profile/README.es.md)

**Kernel 3.18.71, LineageOS 17.1, TTL fix, Droidspaces, and hotspot for the Motorola Moto E5 Play Go.**

[![KenKernel CI](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/actions/workflows/ci.yml)
[![Build LineageOS 17.1 for pettyl](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/actions/workflows/build.yml/badge.svg)](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/actions/workflows/build.yml)
[![Latest KenKernel release](https://img.shields.io/github/v/release/Moto-E5-Play-GO-pettyl/KenKernel?label=KenKernel&color=brightgreen)](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/latest)
[![Public repositories](https://img.shields.io/badge/public_repositories-6-blue)](https://github.com/orgs/Moto-E5-Play-GO-pettyl/repositories)
![Kernel](https://img.shields.io/badge/Linux-3.18.71-orange)
![Device](https://img.shields.io/badge/device-pettyl%20%7C%20XT1920--19-lightgrey)

> ⚠️ **Before flashing anything:** back up your `boot` partition and keep a working stock
> `boot`/firmware image at hand. A custom kernel or boot image can prevent the phone from booting
> or break manufacturer components. Always verify the `SHA256SUMS` of the release you download.
> Flashing is done at your own risk.

---

## Table of Contents

- [The device](#the-device)
- [Organization repositories](#organization-repositories)
- [KenKernel — main kernel](#kenkernel--main-kernel)
- [LineageOS 17.1 — `pettyl-rom`](#lineageos-171--pettyl-rom)
- [Moto-boot — TTL fix + Droidspaces (archived)](#moto-boot--ttl-fix--droidspaces-archived)
- [VirtualAP — hotspot](#virtualap--hotspot)
- [Tech stack](#tech-stack)
- [How to build](#how-to-build)
- [Important rules](#important-rules)
- [Quick links](#quick-links)

---

## The device

![Motorola Moto E5 Play GO](https://cdn2.gsmarena.com/vv/pics/motorola/motorola-moto-e5-play-android-go-edition-2.jpg "Motorola Moto E5 Play GO")

The **Motorola Moto E5 Play Go** (codename **`pettyl`**, model XT1920-19) is the device all of
this organization's work revolves around: kernel, ROM, boot images, and hotspot.

| Component | Specification |
| :--- | :--- |
| SoC | Qualcomm MSM8917 Snapdragon 425 (also cited as MSM8917/MSM8937 in the kernel tree) |
| CPU | Quad-core 4×1.4 GHz Cortex-A53 |
| GPU | Adreno 308 |
| RAM | 1 GB |
| Storage | 16 GB |
| Battery | Li-Ion 2100 mAh |
| Display | 5.34", 960 × 480 px, 18:9 aspect ratio |
| Camera | 8 MP, LED flash |
| Shipped Android | 8.0 (Oreo) |
| Stock kernel | Linux 3.18.71 (public Motorola code `oreo-8.1.0-release-pettyl`) |
| Partition scheme | A-only (`/dev/block/bootdevice/by-name/boot`), 16 MiB `boot` image |

Keeping a 1 GB RAM device on kernel 3.18 alive in the community in 2026 is exactly this project's
motivation: **keep modest hardware alive with modern, well-documented software**.

---

## Organization repositories

All live work lives in the **`Moto-E5-Play-GO-pettyl`** organization.
The old `Ken-perez` account only redirects: nothing new is created or pushed there.

| Repository | Status | What it is |
| :--- | :--- | :--- |
| [`KenKernel`](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel) | ✅ Main · latest release **v1.0.3** | Custom Linux **3.18.71-KenKernel** kernel for `pettyl`. Fork of `elmendezz/KenKernel`; includes the `moto-boot/` folder with the former Moto-boot repository integrated. |
| [`Moto-boot`](https://github.com/Moto-E5-Play-GO-pettyl/Moto-boot) | 📦 **Archived** (no longer pushed to) | Former home of the `boot` images with TTL fix + Droidspaces support. Its content now lives in `KenKernel/moto-boot/`; the TTL releases are preserved here. |
| [`android_device_motorola_pettyl-rom`](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom) | ✅ Active · `lineage-17.1` branch | Device/vendor tree (`device/motorola/pettyl` + `vendor/motorola/pettyl`) to build **LineageOS 17.1** for `pettyl`. |
| [`VirtualAP`](https://github.com/Moto-E5-Play-GO-pettyl/VirtualAP) | ✅ Maintained fork | Hotspot app and engine built on `hostapd`: a real router from a rooted Android phone, with VPN tunneling, Wi-Fi repeater mode, and TTL fix. Fork of `ravindu644/VirtualAP`. |
| [`android_device_motorola_pettyl_sources`](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl_sources) | 📚 Reference | Base source tree for `pettyl`. **Do not confuse** it with `pettyl-rom` (the ROM tree) or with this `.github`. |
| [`.github`](https://github.com/Moto-E5-Play-GO-pettyl/.github) | ✅ This profile | The special repository that renders the organization's profile. |

### Quick map: what should I download?

| I want… | I go to… |
| :--- | :--- |
| A flashable kernel via recovery (OrangeFox/TWRP) or Kernel Flasher | [KenKernel v1.0.3 release](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/tag/v1.0.3-KenKernel) → `KenKernel-v1.0.3-pettyl-AnyKernel3.zip` |
| A ready-to-flash `boot` image with TTL fix (± Magisk) via fastboot | [Moto-boot releases](https://github.com/Moto-E5-Play-GO-pettyl/Moto-boot/releases) (RC1 · RC2 · RC3) |
| The full LineageOS 17.1 ROM | [`pettyl-rom` releases](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/releases) |
| To build the kernel or the ROM from scratch | The [How to build](#how-to-build) section of this profile and each repo's `README.es.md` |

---

## KenKernel — main kernel

![C](https://img.shields.io/badge/C-kernel%203.18.71-55555)
![GCC](https://img.shields.io/badge/AOSP%20GCC-4.8%20arm--eabi--yellow)
![Release](https://img.shields.io/github/v/release/Moto-E5-Play-GO-pettyl/KenKernel?label=latest%20release&color=brightgreen)

Custom Linux **3.18.71-KenKernel** kernel for the Moto E5 Play Go (`pettyl`, MSM8917/MSM8937),
based on Motorola's public code for `oreo-8.1.0-release-pettyl` (via the
`elmendezz/android_kernel_motorola_pettyl` mirror). Current documentation, in Spanish:
[`README.es.md`](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/blob/main/README.es.md)
(the English `README.md` is outdated).

### How it differs from the stock kernel

| Feature | Detail |
| :--- | :--- |
| Base | Linux `3.18.71-KenKernel`, built with **AOSP GCC 4.8 `arm-eabi-`** — the same compiler as the stock kernel. **GCC 4.8 is mandatory for it to boot**: v1.0.0–v1.0.2 built with GCC 8.3 never booted on real hardware. |
| Stock-aligned configuration (v1.0.3) | `performance` governor by default (all six CPU governors remain built in), no `CONFIG_CPU_THERMAL` or thermal emulation, and `gzip/bzip2/lzma` initramfs decompression like stock. This fixed the boot hang observed on the phone. |
| Legacy F2FS | `fs/f2fs` synced with the Motorola/LineageOS legacy variant: `CONFIG_F2FS_RESERVED_SPACE=y` and the `add_free_nid()` concurrency fix in `node.c`. |
| TTL (`CONFIG_NETFILTER_XT_TARGET_HL=y`) | Enables TTL adjustment to share a connection bypassing carrier counting: this is the piece Moto-boot images and VirtualAP's TTL fallback depend on. |
| Live controls (`CONFIG_KENKERNEL_LIVE=y`) | Root-only sysfs directory at `/sys/kernel/kenkernel`: `version`, `release`, `selinux_mode` (hot enforcing/permissive toggle), and `wifi_profile` (`balanced` / `powersave` / `performance` for cfg80211). |
| Stock WLAN compatibility | A compatibility path in `kernel/module.c` **limited** to the stock `wlan`/`pronto_wlan` modules, whose `genksyms` CRCs don't match the public code (174 of 289 CRCs match; 115 differ). Everything else still passes strict `CONFIG_MODVERSIONS` checks. Without this path, the stock Wi-Fi module would not load. |
| Own defconfig | `arch/arm/configs/kenkernel_pettyl_defconfig`, derived from the stock `.config`: keeps `LOCALVERSION="-KenKernel"`, `LOCALVERSION_AUTO` off, `NETFILTER_XT_TARGET_HL=y`, `KENKERNEL_LIVE=y`, `F2FS_RESERVED_SPACE=y`, `performance` governor, and no `CPU_THERMAL`. |

> 📌 **Known note:** `include/linux/kenkernel.h` still declares `KENKERNEL_VERSION "1.0.0"`,
> so `/sys/kernel/kenkernel/version` may show `1.0.0` even on v1.0.3.
> **The release tag is what counts.**

### Release artifacts (v1.0.3)

| Asset | What it is for |
| :--- | :--- |
| `KenKernel-v1.0.3-pettyl-AnyKernel3.zip` | Flashable ZIP (OrangeFox/TWRP/Kernel Flasher). It carries the **raw `Image`** of the kernel — not `zImage`! — plus `dt.img`, and its pinned MagiskBoot v30.7 recompresses the image inside the stock zImage wrapper. It only replaces kernel and `dt.img`; ramdisk, cmdline, and manufacturer modules are preserved. |
| `KenKernel-v1.0.3-pettyl-zImage` | Compiled ARM `zImage`, for inspection or manual use. |
| `KenKernel-v1.0.3-pettyl-dt.img` | QCDT device-tree image. |
| `KenKernel-v1.0.3-pettyl_defconfig` | Full configuration used for the build. |
| `SHA256SUMS` | SHA-256 checksums of the above. Always verify them! |

Published versions: `v1.0.0-KenKernel` · `v1.0.1-KenKernel` · `v1.0.2-KenKernel` · **`v1.0.3-KenKernel`** (current).

<details>
<summary>⚠️ History not to repeat: the <code>v1.0.0</code> ZIP and MagiskBoot v31.1</summary>

The first AnyKernel3 ZIP failed in OrangeFox with `Splitting image failed. Aborting...` because
**Magisk v31.1's `magiskboot` rejected the stock `pettyl` `zImage`** (`invalid gzip header`).
The assets were rebuilt with AnyKernel3's pinned **Magisk v30.7** MagiskBoot and with the raw
`Image` instead of `zImage` inside the ZIP. If your ZIP predates that fix, download it again and
compare its SHA-256 against `SHA256SUMS`.

Also: feeding an already-compiled `zImage` into the repack path would produce a **double gzip
layer** and a kernel that does not boot. The ZIP always carries the raw `Image`.

</details>

### Continuous integration

| Workflow | Trigger | What it does |
| :--- | :--- | :--- |
| `.github/workflows/ci.yml` | Push to `main`, PRs, and manual runs | Downloads and verifies (SHA-256) AOSP GCC 4.8, checks the stock-aligned profile compiles with `gcc version 4.8`, computes the next `vX.Y.Z-KenKernel` version, builds, packages the AnyKernel3 ZIP, verifies with `check-dist.sh`, and —on pushes to `main`— **automatically publishes a new release**. |
| `.github/workflows/release.yml` | Push of a `v*` tag | Publishes the verified assets on that tag's release. |

> 🚨 **Mind your pushes:** a push to KenKernel's `main` (even docs-only) can create a new release
> and tag. For changes that must not publish a release, use `[skip ci]`.

---

## LineageOS 17.1 — `pettyl-rom`

![Motorola Moto E5 Play GO](https://github.com/user-attachments/assets/565a3313-7d59-4df9-a8a0-0e5582f25d86)

Device and vendor tree to bring **LineageOS 17.1** to `pettyl`:

- **Device tree:** `device/motorola/pettyl`
- **Vendor tree:** `vendor/motorola/pettyl`
- **Default branch:** `lineage-17.1`

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-17.1 --depth=1 --git-lfs
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
lunch lineage_pettyl-userdebug
mka bacon -j$(nproc --all)
```

### ROM releases

| Release | Contents |
| :--- | :--- |
| `lineage-17.1-20261227-UNOFFICIAL-pettyl` | First published build (2026-12-27). |
| `lineage-17.1-20261227-UNOFFICIAL-pettyl-v2` | Fixed: no `compatibility.zip`. |
| **`lineage-17.1-20261227-UNOFFICIAL-pettyl-v3`** | Fixed: no `compatibility.zip` or erase/BLKDISCARD. Assets: ROM ZIP (~536 MB), `boot.img`, `boot-diag-ofoxkernel-pettyl.img`, and `SHA256SUMS`. |

---

## Moto-boot — TTL fix + Droidspaces (archived)

> 📦 `Moto-boot` is **archived**: its content (workflow, tools, docs, and reference `boot` image —
> 17 files) was integrated into the **`KenKernel/moto-boot/`** folder.
> This repository preserves the releases, which **must never be overwritten** (they are closed tags).

**16 MiB** `boot` images for `pettyl` / XT1920-19 with Linux 3.18.71 ARM32, Android 10 /
LineageOS 17.1, **TTL fix**, and **Droidspaces** support, in stock and KenKernel variants, with and
without integrated Magisk v30.7.

| Release | Assets | What it was |
| :--- | :---: | :--- |
| `v1.0.0-ttl-rc1` | 14 | First RC: KenKernel and stock+HL variants. Tested on hardware. |
| `v1.0.0-ttl-rc2` | 18 | Visible kernel version + Magisk 30.7. Tested on hardware. |
| `v1.0.0-ttl-rc3` | 22 | Full TTL fix + Droidspaces support (config fragment, docs, patches, and layouts). **Published and verified in CI** (`SHA256SUMS`, configs, headers, Magisk), **but not yet tested on a physical phone**: we do not claim it boots without hardware confirmation. |

Each release includes the four images (`boot-stock-original`, `boot-stock-ttl`,
`boot-kenkernel-ttl`, and their `…-magisk30.7` variants), the `.config` files used, config diffs,
`droidspaces.fragment`, `DROIDSPACES.es.md`, `README-TTL.es.md`, `RELEASE_NOTES-TTL-rcN.es.md`,
`build-info.txt`, and `SHA256SUMS`.

<details>
<summary>🧰 How a Moto-boot image is built (technical summary)</summary>

1. The workflow (manual, `workflow_dispatch`) clones KenKernel at a fixed tag, applies the patch
   `tools/patches/0001-xt_qtaguid-avoid-dev_get_stats.patch` (adaptation to 3.18 of Droidspaces
   patch 01: avoids a panic in `iface_stat_fmt` by leaving interface statistics at zero),
   merges `tools/droidspaces.fragment` with `tools/apply_kconfig_fragment.py`, validates the
   Kconfig-resolved config **before** building and the config extracted from the `zImage`
   **afterwards**, builds with AOSP GCC 4.8, and packages.
2. `tools/repack_boot.py` keeps the stock header (only `kernel_size` changes), cmdline, ramdisk,
   and DTB/QCDT, and pads with `0xFF` up to 16 MiB. In Magisk images only ramdisk, `ramdisk_size`,
   and `id` change: kernel, DTB, and cmdline are identical to the TTL variant.
3. `tools/patch_magisk.py` extracts `magiskboot` from the official **Magisk v30.7** APK and runs
   it with `qemu-arm-static`. (The loose `magiskboot_v28/v30.7` binaries in the old repo root are
   used by nobody: do not treat them as the source.)
4. The build timestamp is fixed —
   `KBUILD_BUILD_TIMESTAMP="Sat Dec 26 12:00:00 UTC 2026"` — because Android 10 shows
   "Not available" if `uname.version` does not match the weekday regex
   (`tools/check_kernel_version.py`); the banner must read
   `#1 SMP PREEMPT Sat Dec 26 12:00:00 UTC 2026`, with no `+` suffix. Expected versions:
   `3.18.71-stock-ttl` and `3.18.71-KenKernel`.

> ⚠️ The workflow survives as an exact copy in `KenKernel/moto-boot/.github/workflows/build.yml`,
> but GitHub only runs workflows from `.github/workflows/` at the root: it is inactive.
> Reactivating it requires moving it, adapting paths, and deciding which repo it publishes to.
> And mind this: it runs `gh release upload --clobber` — pointing it at an old tag would
> **overwrite already-published assets**. A new release always gets a new tag, title, notes, and artifact.

</details>

<details>
<summary>🐳 Sober Droidspaces on kernel 3.18: what works and what doesn't</summary>

`droidspaces.fragment` is **Droidspaces v7.6.0**'s contract for this kernel. The 3.18 limitations
are expected and **are not bugs**:

- ❌ No `--pids-limit`, no unprivileged containers, no cgroup v2, no cgroup namespace,
  no new mount API → rootless does not apply, and `droidspaces check` shows *Cgroup v2*,
  *Cgroup namespace*, *New mount API*, and *Process limit* in yellow.
- ❌ `systemd` 258+ does not boot on 3.18: use OpenRC (Alpine/Artix/Gentoo) or systemd ≤ 257.
- ❌ Droidspaces patch 02 (cgroup prefix) does not apply: it touches cgroup v2 and 3.18 only has v1.
- ✅ `CONFIG_ANDROID_PARANOID_NETWORK` is disabled **on purpose**: Droidspaces requires it to give
  network access to containers (it removes the socket filter by `aid_inet`/`net_raw`/`net_admin`);
  the implication is documented in `docs/DROIDSPACES.es.md`.
- ✅ `CONFIG_NETFILTER_XT_MATCH_OWNER` must stay **disabled**: `XT_QTAGUID=y` depends on it.
- ✅ Real equivalents on 3.18: `IP_NF_TARGET_MASQUERADE`/`IP6_NF_TARGET_MASQUERADE`,
  `NETFILTER_XT_TARGET_REDIRECT`, and `NF_CT_NETLINK` (there is no `CONFIG_CGROUP_PIDS`,
  `NF_NAT_REDIRECT`, or `NF_CONNTRACK_NETLINK`).

</details>

---

## VirtualAP — hotspot

Fork of [`ravindu644/VirtualAP`](https://github.com/Moto-E5-Play-GO-pettyl/VirtualAP): turns a
rooted Android phone into a **real router** — `hostapd`-powered hotspot, VPN tunneling, Wi-Fi
repeater mode, and static gateway, all from a ~7 MB APK.

- On kernel 3.18 there is no eBPF TC, so its TTL fix uses the **`iptables` mangle fallback** and
  depends on `CONFIG_NETFILTER_XT_TARGET_HL=y` (which is why KenKernel ships it enabled!);
  upstream TTL 1 exists only via the eBPF path on newer kernels.
- Before touching this repo, read its `AGENTS.md` (it is binding): static C with musl, `minSdk=26`,
  no new dependencies, commits with `git commit -s` and conventional prefixes
  (`app:`, `backend:`, `fix:`, `scripts:`, `ci:`, `docs:`…), version bumps only via
  `make bump NEW=x.y.z`.

```sh
./scripts/build-static.sh [aarch64] [armhf]   # Docker: hostapd/dnsmasq from externals/
make aarch64 armhf                            # or directly:
make check                                    # netlink tests (require root)
./build.sh [release]                          # from Android/
```

---

## Tech stack

![C](https://img.shields.io/badge/C-kernel%20and%20VirtualAP-00599C?logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-build%20tools-3776AB?logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-build%20and%20CI%20scripts-4EAA25?logo=gnu-bash&logoColor=white)
![Makefile](https://img.shields.io/badge/Makefile-Kbuild%20%2F%20Kconfig-02303A)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%20%2F%20releases-2088FF?logo=githubactions&logoColor=white)
![AOSP GCC 4.8](https://img.shields.io/badge/AOSP%20GCC-4.8%20arm--eabi--yellow)
![Magisk](https://img.shields.io/badge/Magisk-v30.7-00A98F)
![LineageOS](https://img.shields.io/badge/LineageOS-17.1-167545?logo=lineageos&logoColor=white)

- **Languages:** C (the bulk of KenKernel), ARM assembly, Makefile/Kconfig, Python (Moto-boot
  patching, repacking, and verifiers), Shell (build, CI, and ROM scripts).
- **Toolchains:** AOSP GCC 4.8 `arm-eabi-` (mandatory on stock/Moto-boot kernels; the tree also
  builds with ARM GNU 8.3-2019.03 thanks to compatibility patches, but **with GCC 8.3 the kernel
  did not boot on the phone**).
- **Packaging:** AnyKernel3 + pinned MagiskBoot v30.7 (binary SHA-256 and compiler tarball SHA-256
  verified in CI), `repack_boot.py` to 16 MiB with `0xFF` padding.

---

## How to build

<details>
<summary>🧱 KenKernel (from the repo root)</summary>

```sh
export CROSS_COMPILE="$HOME/toolchains/arm-eabi-4.8/bin/arm-eabi-"
export PATH="$(dirname "$CROSS_COMPILE"):$PATH"

./kenkernel/scripts/build-kenkernel.sh     # → out/arch/arm/boot/zImage (+ raw Image)
./kenkernel/scripts/package-anykernel.sh   # → AnyKernel3 ZIP + assets + SHA256SUMS in kenkernel/dist/
./kenkernel/scripts/check-dist.sh kenkernel/dist 1.0.3   # verifies SHA, structure, and that the ZIP carries the raw Image
```

Useful manual check:

```sh
export ARCH=arm
export LOCALVERSION=""
make O=out CC="${CROSS_COMPILE}gcc" kenkernel_pettyl_defconfig
make O=out CC="${CROSS_COMPILE}gcc" -j"$(nproc)" zImage
scripts/extract-ikconfig out/arch/arm/boot/zImage | grep -E 'KENKERNEL|F2FS_RESERVED|CPU_FREQ_DEFAULT_GOV|CPU_THERMAL'
```

Requirements: Linux (tested on Ubuntu 24.04), host GCC, `bc`, `bison`, `flex`, Python 3, and
standard kernel build tools. The packaging `dt.img` ships prebuilt in `kenkernel/prebuilt/dt.img`.

</details>

<details>
<summary>📱 LineageOS 17.1 for pettyl (`pettyl-rom`)</summary>

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-17.1 --depth=1 --git-lfs
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
lunch lineage_pettyl-userdebug
mka bacon -j$(nproc --all)
```

Full builds also need the KenKernel integrated into the device tree (the release ZIPs already
include it).

</details>

<details>
<summary>🔥 TTL / Droidspaces boot images (Moto-boot)</summary>

The full flow lives in `KenKernel/moto-boot/` (`tools/` + manual workflow): `xt_qtaguid` patch,
`droidspaces.fragment` merge, config validation with `tools/check_kernel_config.py`, GCC 4.8 build,
repack to 16 MiB with `repack_boot.py`, optional Magisk v30.7 integration with
`patch_magisk.py`, and prerelease publication. Remember: **never reuse** the
`v1.0.0-ttl-rc1/rc2/rc3` tags — the workflow uploads assets with `--clobber` and would overwrite
already-published releases.

</details>

---

## Important rules

These rules were born from real mistakes during development; they are the law in this organization:

1. **Backup first.** Never flash without a stock `boot` partition backup at hand.
2. **GCC 4.8 rules.** The `pettyl` kernel only boots reliably with AOSP GCC 4.8 `arm-eabi-`.
3. **The ZIP carries the raw `Image`, never `zImage`** (double gzip = no boot). Pinned MagiskBoot
   **v30.7**; v31.1 breaks repacking of this device's stock `zImage`.
4. **Never touch published releases.** Moto-boot publishes with `--clobber`: always a new tag.
   And a push to KenKernel's `main` auto-publishes a release — if that's not wanted, `[skip ci]`.
5. **Never reuse old tags** (`v1.0.0-ttl-rc1/rc2/rc3`, `v1.0.x-KenKernel`) for new artifacts.
6. **Fixed build timestamp** in Moto-boot (`Sat Dec 26 12:00:00 UTC 2026`): without it, Android 10
   hides the kernel version.
7. **Droidspaces on 3.18:** do not enable `CONFIG_NETFILTER_XT_MATCH_OWNER` (breaks QTAGUID) or
   re-enable `CONFIG_ANDROID_PARANOID_NETWORK` without updating the docs; do not invent Kconfig
   options that don't exist on 3.18.
8. **Never claim hardware support without testing it.** The Moto-boot RC3 is CI-verified, but still
   pending testing on a physical phone.
9. **Always verify `SHA256SUMS`** before and after downloading any asset.
10. **The account is the organization.** Nothing new in the old `Ken-perez` account: it only redirects.

---

## Quick links

| Resource | Link |
| :--- | :--- |
| 🚀 KenKernel — latest release | <https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/latest> |
| 🧱 KenKernel v1.0.3 (tag) | <https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/tag/v1.0.3-KenKernel> |
| 📱 LineageOS 17.1 — latest release | <https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/releases> |
| 🔥 Moto-boot — TTL/Droidspaces releases | <https://github.com/Moto-E5-Play-GO-pettyl/Moto-boot/releases> |
| 📶 VirtualAP | <https://github.com/Moto-E5-Play-GO-pettyl/VirtualAP> |
| 📚 pettyl base sources | <https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl_sources> |
| 💬 Community on Telegram | <https://t.me/motoe5playgodev> |

---

## Credits and provenance

- **Motorola Mobility LLC** — public `oreo-8.1.0-release-pettyl` kernel code
  (`MotorolaMobilityLLC/kernel-msm` and `motorola-kernel`).
- **`elmendezz`** — base kernel mirror (`android_kernel_motorola_pettyl`), LineageOS device maintainer.
- **LineageOS Project** — Android 17.1 (`lineage-17.1` branch) and the legacy F2FS variant used in v1.0.3.
- **`ravindu644`** — original VirtualAP.
- **AnyKernel3 / Magisk** — flashable packaging and Magisk v30.7 integration.
- **Droidspaces** — the 3.18 container configuration contract documented in Moto-boot.

---

<sub>Profile of the <b>Moto E5 Play Go &lt;pettyl&gt; Work</b> organization · Moto E5 Play Go (`pettyl`, XT1920-19) ·
KenKernel 3.18.71 · LineageOS 17.1 · TTL fix · Droidspaces · VirtualAP — documentation in English
([Spanish version](https://github.com/Moto-E5-Play-GO-pettyl/.github/blob/main/profile/README.es.md)). Built with GCC 4.8 and lots of love for modest hardware. 📱</sub>
