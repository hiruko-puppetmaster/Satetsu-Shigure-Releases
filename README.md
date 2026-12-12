# Satetsu Shigure — X6882 release artifacts

Prebuilt **boot image** artifacts for the Infinix Hot 50 4G (X6882),
GKI 5.10 kernel. The source lives in
[`hiruko-puppetmaster/kernel_common_5.10`](https://github.com/hiruko-puppetmaster/kernel_common_5.10);
this repository exists so binary release assets are kept separate from the
kernel source tree.

## Latest release

**`satetsu-shigure-v3-11-1`** — GKI **5.10.276** + GrayRavens v3.10

| Item | Value |
|---|---|
| Kernel release | `5.10.276-android12-9-Satetsu-Shigure` |
| ACK source | `d5c0b800f887a6b039cdd63a165cfc1806b872fa` (5.10.276) |
| Source commit | `240e6fd5fcf33fb8bf471eba7f09a915e8d97889` |
| CI run | `48807422193` |
| KernelSU-Next | `038d337d07a856891758ad72b246374d89dccccd` (version 33746) |
| SuSFS | `6205b1e5c24710b3b07505a2e6984dbba7dcf6a6` (v2.4.0) |
| `module_layout` | `0x7c24b32d` |
| ABI gate | `required=1395 crc_mismatch=0` / `kmi=7298 crc_mismatch=0` |

### Artifact

| File | Bytes | SHA-256 |
|---|---:|---|
| `Satetsu-Shigure-X6882-GKI510-v3-11-1-20261211T151532Z.zip` | 19,807,479 | `b50d33802f86cc58260882cfe7bf499280393a99f237d1a267f6164ab8a7b790` |
| embedded `Image` | 41,222,228 | `d06bce0270d4ede32523b6ec1593e0f69c6a8177e82b46b5fd7f28066d75c9a2` |
| embedded `Image.gz` | 16,769,279 | round-trips to the `Image` above |

The zip is an AnyKernel3 package with `BLOCK=boot` and
`IS_SLOT_DEVICE=auto`. It contains no `dtb`, `vendor_ramdisk` or
`vendor_patch`, so it writes `boot<active-slot>` only.

## Verify before flashing

```sh
gh release download satetsu-shigure-v3-11-1 \
  --repo hiruko-puppetmaster/satetsu-shigure-releases \
  -p '*.zip*' -D v3-flash
cd v3-flash
sha256sum -c Satetsu-Shigure-X6882-GKI510-v3-11-1-20261211T151532Z.zip.sha256
# expect b50d33802f86cc58260882cfe7bf499280393a99f237d1a267f6164ab8a7b790
```

## Install (recovery, boot partition only)

> **Brick-safety:** this is a boot-only artifact. Never flash `super`,
> `super_sparse`, `product`, `vendor`, `vendor_dlkm`, `vendor_boot`,
> `init_boot`, `vbmeta`, `dtbo`, `preloader`, `lk`, or NVRAM. Never use
> `fastboot -w`. Never switch SELinux to Permissive.

1. Copy the verified zip to `/sdcard/Download/`.
2. Reboot to recovery (PBRP).
3. Back up the current `boot` partition.
4. Install the zip. Confirm the recovery log targets the active slot
   (`boot_b` if the device is on slot `b`).
5. Reboot to system.

Post-boot check:

```sh
adb shell uname -r
# 5.10.276-android12-9-Satetsu-Shigure
adb shell su -c 'ls /sys/kernel/grayravens'
```

## Rollback

Reflash the previous release (`satetsu-shigure-v3-9-1`, 5.10.274) in
recovery, or restore the `boot` backup taken before installing.

## Contents

Each release zip includes:

- `Image.gz` — the kernel payload
- `satetsu_shigure_v3_gaming.sh` — per-game GrayRavens arming script
- `GAMING_V3.md` — usage and measurement notes
- `satetsu_shigure_v2_tune.sh` — base tuning script
