<div align="center">

# 🧬 vmlinux-btf

**Supply kernel BTF to OpenWrt firmware built without it, so dae / daed / honk start.**

[![Build](https://github.com/kenzok8/vmlinux-btf/actions/workflows/build.yml/badge.svg)](https://github.com/kenzok8/vmlinux-btf/actions/workflows/build.yml)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
![Kernel](https://img.shields.io/badge/kernel-6.6%20%7C%206.12%20%7C%206.18-orange.svg)

**[简体中文](README.md) | English**

</div>

---

## 🤔 Why

dae / daed / honk load **CO-RE eBPF** programs that need the running kernel's BTF.

| Kernel | `/sys/kernel/btf/vmlinux` | daed / honk start |
|--------|:--:|:--:|
| `CONFIG_DEBUG_INFO_BTF` enabled (ImmortalWrt 25.12, …) | ✅ present | ✅ yes |
| Not enabled (stock OpenWrt, online ImageBuilder images) | ❌ absent | ❌ **fails** |

Many firmwares ship **without** BTF, so daed / honk won't start. Installing this package fixes that.

## ⚙️ How it works

```
OpenWrt kernel source + .config
        │  enable DEBUG_INFO_BTF, build a shadow kernel
        ▼
   shadow vmlinux  ──pahole──▶  detached vmlinux.btf
        │  package & install
        ▼
/usr/lib/debug/boot/vmlinux-<release>
        │
        ▼
cilium/ebpf falls back here when
/sys/kernel/btf/vmlinux is absent → daed / honk start ✓
```

> The package version tracks the kernel version (`PKG_VERSION = LINUX_VERSION`).
> BTF is compatible within a kernel minor series, so a `6.6.x` package works on
> other `6.6.y` firmware.

## 📦 Support matrix

| Kernel | SDK | Pkg fmt | Typical firmware |
|:--:|:--:|:--:|:--|
| `6.6.x` | ImmortalWrt 24.10 | IPK | Stock OpenWrt 24.10 and 24.10-based images |
| `6.12.x` | ImmortalWrt 25.12 | APK | 25.12-based images that lack BTF |
| `6.18.x` | master / custom kernel | APK / IPK | master and derivative images on 6.18 kernels; pick by package manager |

> ImmortalWrt's own images usually ship BTF in-kernel and don't need this package.

## 🚀 Install

```sh
# 1. Confirm the firmware really lacks BTF
[ -e /sys/kernel/btf/vmlinux ] && echo "BTF present, skip" || echo "BTF missing, install"

# 2. Check kernel version + arch, download the matching package, install
uname -r            # e.g. 6.6.141  → pick the 6.6.x package
opkg install ./vmlinux-btf_*.ipk     # or: apk add ./vmlinux-btf-*.apk

# 3. Restart daed / honk
/etc/init.d/daed restart   # or /etc/init.d/honk restart
```

## 🔨 Build it yourself

```sh
gh workflow run build.yml
```

Builds all 9 architectures × {24.10 IPK, 25.12 APK} and publishes them to
[Releases](../../releases/tag/latest).

## 🙏 Credit

Recipe adapted from [sbwml](https://github.com/sbwml/package_kernel_vmlinux-btf) / [QiuSimons](https://github.com/QiuSimons/vmlinux-btf) `vmlinux-btf`.

---

<div align="center">
<sub>BTF support for <a href="https://github.com/kenzok8/openwrt-daede">openwrt-daede</a>, <a href="https://github.com/kenzok8/openwrt-honk">openwrt-honk</a> and other eBPF dependencies</sub>
</div>
