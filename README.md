<p align="center"><img src="boot/opencore/Docs/Images/banner.png" alt="HackiOS OpenCore" width="100%"></p>

# HackiOS UEFI for Sapphire

A UEFI for the Xiaomi Redmi Note 13 4G (Sapphire, SM6225-AD / Khaje). The phone's own bootloader starts it like
any boot image, and from there it can start the Sapphire port of [HackiOS-XNU](https://github.com/HouseOfBalance/hakios-xnu-kernel-for-sapphire).

This repository is a source port for Sapphire. The validated workflow uses a saved DTB and portable QEMU. The
generated image is RAM-only, with UFS and unrestricted storage operations disabled.

The loader passes the FocalTech SE2 pin and clock settings, TLMM and GCC register ranges, the parent
interrupt, both Adreno 610v2 power domains and the twelve KGSL clock votes to XNU. The bootloader
leaves the touch controller and GPU alone.

## Download

Releases are not published yet. Build the source locally and inspect the generated image before using it.

| File | What it does |
| --- | --- |
| `UEFI-sapphire.img` | RAM-only Sapphire image for inspection and portable QEMU. It does not contain a recovery installer. |
| `OpenDuet` and loader outputs | Source-built boot components used by the Sapphire QEMU checks. Keep these outputs local. |

## Try it

1. Build the Sapphire image from a saved DTB.
2. Test the loader and kernel in portable QEMU.
3. If you later test on compatible hardware, use RAM-only boot:

```sh
fastboot boot UEFI-sapphire.img
```

It must run from memory. This repository does not provide a flashing workflow for Sapphire.

## adb, with no Android

Plug the cable in while the UEFI is on the screen:

```sh
adb shell info                          # the processor and the screen
adb shell log                           # what was said since the start
adb shell frame                          # a read-only framebuffer sample
adb shell reboot                         # leave the RAM-only run
```

Storage, partition reads, firmware writes and unrestricted shell commands are not part of this Sapphire port.
The remaining diagnostic commands are documented in [TWRP.md](boot/opencore/Docs/TWRP.md#the-uefi-over-adb).

## It did not start?

Open an issue with the QEMU log, the build configuration and the exact Sapphire milestone. Do not publish a raw
device dump because it can contain serial numbers and other private data.

## Build it

You need Python 3.12 and LLVM (`clang`, `lld`).

The [Sapphire workflow](.github/workflows/sapphire.yml) builds the RAM loader with a placeholder identity,
checks its resource tables and ARMv8.0 instructions, and starts seven cores with a standalone QEMU PSCI
probe. The full XNU boot runs locally with the kernel checkout.

```sh
arch/arm64/boot/build.sh                # the loader
python3 tools/test_sapphire.py          # offline board checks
python3 tools/opencore-kit.py --help    # image packaging options
```

| Path | What |
| --- | --- |
| `boot/opencore/Platform/OpenDuet/` | the UEFI |
| `arch/arm64/boot/` | the loader the UEFI starts, and `dts/`, a folder for each phone |
| `boot/opencore/` | `./opencore`, the tool that makes both for a phone, and its [documentation](boot/opencore/Docs/Configuration.md) |
| `tools/ios/` | iOS from your own IPSW, sent to the phone's memory |

The kernel, the drivers and the GPU engine are in
[hakios-xnu-kernel-for-sapphire](https://github.com/HouseOfBalance/hakios-xnu-kernel-for-sapphire).

Want to add a phone? [AddingYourPhone.md](boot/opencore/Docs/AddingYourPhone.md), then [CONTRIBUTING.md](CONTRIBUTING.md).
Want to talk? https://t.me/+IyKi1Hx3vdRlMTRi

## Licence

The loader is under the APSL 2.0, most of the rest under MIT; [NOTICE.md](NOTICE.md) says which is which. Apple has nothing to do with this
project. There are no Apple files here, so please do not send any. No warranty: it is your phone, keep a copy of `boot`.
