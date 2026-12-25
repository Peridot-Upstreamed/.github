<p align="center">
  <img src="https://raw.githubusercontent.com/Peridot-Upstreamed/.github/main/profile/assets/banner.png" alt="Peridot Upstreamed: Linux 6.12 for POCO F6 / Redmi Turbo 3" width="100%" />
</p>

# Linux 6.12 for POCO F6

**Peridot Upstreamed** works on a **Linux 6.12** kernel and Android device trees for **POCO F6 / Redmi Turbo 3 (peridot)**, Snapdragon 8s Gen 3.

[All repositories](https://github.com/orgs/Peridot-Upstreamed/repositories) · [Recovery zip template](https://github.com/Peridot-Upstreamed/AnyKernel3-Peridot-6.12)

> [!NOTE]
> This is work in progress. Only the repositories below are public, and there is no public release yet.

## Device

| | |
| --- | --- |
| Names | POCO F6, Redmi Turbo 3 |
| Codename | `peridot` |
| Chip | Snapdragon 8s Gen 3 (SM8635) |
| Kernel | Linux 6.12, based on the Android common kernel |

## Public repositories

| Repository | What it is | Branch |
| --- | --- | --- |
| [AnyKernel3-Peridot-6.12](https://github.com/Peridot-Upstreamed/AnyKernel3-Peridot-6.12) | Recovery zip template that installs a complete 6.12 kernel | `main` |

## Install a kernel zip

A 6.12 kernel is a set of five images that belong together: `boot`, `vendor_boot`, `dtbo`, `vendor_dlkm` and `system_dlkm`. The template checks all of them before it writes anything, and compares each partition with its image afterwards.

```sh
adb sideload peridot-<name>-recovery.zip
```

> [!WARNING]
> Keep the images of a working kernel at hand before you flash. If a step fails after writing has started, do not boot Android. Flash a complete image set with fastboot instead.

[How the template works and how to make a zip](https://github.com/Peridot-Upstreamed/AnyKernel3-Peridot-6.12#readme)

## Credits

- [osm0sis](https://github.com/osm0sis/AnyKernel3): AnyKernel3
- [Pzqqt](https://github.com/Pzqqt/AnyKernel3): 64-bit tools and the OTA snapshot check
- [capntrips](https://github.com/capntrips): lptools, httools and snapshotupdater
- [topjohnwu](https://github.com/topjohnwu/Magisk): magiskboot and busybox

This project is not affiliated with Xiaomi, POCO, Redmi or Qualcomm.
