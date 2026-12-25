**Custom Linux kernels for DSM - with support for the hardware Synology left out.**

Synology's kernel only knows about the hardware in the box they sold you. Run
DSM on your own machine and much of it is invisible: the network card, the
sensors, the GPU. These builds add that support back.

> 🔒 **Kernel 5.10.55** - the version DSM 7.x requires. Not a choice: DSM's own
> drivers are compiled against it and won't load against anything else. The
> graphics drivers on top of it come from Linux 6.18.

**How you get it:** in Arc, choose the kernel under **Kernel** on the Model
step (Synology's official one or this custom one) and build the loader again.
Arx always uses the custom kernel.

---

## ⚡ Quick check: will my hardware work?

### 🖥️ Processor

- ✅ **Intel** - any modern CPU with up to 24 threads → use `epyc7002`
- ✅ **AMD** - any modern CPU with up to 24 threads → use `epyc7002`
- ✅ **More than 24 threads, Intel or AMD** → use `epyc7003`, it uses up to 128
- ✅ **Hybrid CPUs** - P-cores and E-cores handled properly, see [below](#-hybrid-cpus-p-cores--e-cores)
- ⚠️ **Thread limits** - each build uses as many threads as Synology's kernel for
  that platform, see [the table](#-which-build-do-i-download)

> 💡 **Don't let the name fool you.** `epyc7002` is **not** AMD-only and has
> nothing to do with owning an EPYC server. It's Synology's name for their
> generic x86 image, and it's the right pick for almost every self-built
> machine - Intel or AMD, desktop or server.

### 🎮 Graphics

- ✅ **Intel** integrated, 6th gen up to Core Ultra 300 (Lunar, Panther and Wildcat Lake;
  the newest not all tested yet, see [Intel](#-intel))
- ✅ **Intel Arc A-series** - A310, A380, A580, A750, A770
- 🧪 **Intel Arc B-series** - B570, B580
- ✅ **Shared Intel graphics (SR-IOV)** - for DSM in a virtual machine, see [below](#-shared-intel-graphics-sr-iov)
- ✅ **AMD Radeon RX 6000** - the full line, 6400 through 6900
- ✅ **AMD Radeon RX 7000** - 7600 through 7900
- 🧪 **AMD Radeon RX 9000** - 9060, 9070
- ✅ **AMD integrated** - Ryzen APUs up to Ryzen 7040 / 8040
- 🧪 **AMD Ryzen AI 300** (Radeon 800M) - untested
- 🧪 **Older AMD cards** - Radeon HD 7000 and R9 200 series, FirePro D700
- ➖ **NVIDIA** - not in this kernel; use the **DSM Nvidia Driver Package** instead
- ❌ **Monitor output** - transcoding only, see [Graphics](#-graphics)

### 🌐 Network

- ✅ **Realtek 2.5G** - RTL8125
- ✅ **Realtek 5G** - RTL8126
- ✅ **Realtek 10G** - RTL8127
- ✅ **Realtek gigabit** - RTL8111/8168, RTL8169
- ✅ **Realtek USB** - RTL8152 (100M), RTL8153 (1G), RTL8156 (2.5G), RTL8157 (5G)
- ✅ **Intel** - gigabit (e1000e, igb), 2.5G (igc), 10G (ixgbe), 10G–40G (i40e), up to 100G (ice)
- ✅ **Aquantia / Marvell 10G** - atlantic (AQtion), Marvell's own driver 2.5.12, with Wake-on-LAN on the AQC113 family too
- ✅ **Tehuti / Marvell 10G** - tn40xx, tehuti
- ✅ **Other USB adapters** - ASIX AX88179 (1G), Aquantia AQC111 (5G) and more
- ✅ **Server cards** - Mellanox (mlx4, mlx5), Broadcom (tg3, bnx2x, bnxt), Solarflare (sfc), QLogic (qede, qlcnic)

### 💾 Storage

- ✅ **SATA / AHCI** - onboard ports, plus port multipliers
- ✅ **NVMe** - including M.2 and U.2
- ✅ **LSI / Broadcom HBAs** - the 92xx/93xx/94xx family (mpt3sas), and the
  newer 95xx (mpi3mr)
- ✅ **LSI MegaRAID** - including the SAS cards (megaraid_sas)
- ✅ **Broadcom / Microsemi** - smartpqi, HP Smart Array (hpsa)
- ✅ **Adaptec** - aacraid
- ✅ **Areca, 3ware, Marvell, Intel C600** - arcmsr, 3w-9xxx/3w-sas, mvsas, isci;
  SATA disks work on these SAS ports too
- ✅ **USB storage** - including UAS

> 💡 **HBAs in IT mode are the usual pick** for passing disks straight through
> to DSM. The LSI 9200/9300 series are the classic choice and work out of the
> box.

### 🔌 Other

- ✅ **Coral Edge TPU** - PCIe/M.2 cards (apex driver) and the USB stick (Frigate etc.)
- ✅ **Sensors** - CPU temperature (Intel, AMD), mainboard fan and voltage chips
  (Nuvoton, ITE IT5571, Fintek, Winbond)
- ✅ **USB** - USB 3 (xHCI), USB serial adapters, USB audio
- ✅ **Audio** - onboard HD Audio
- ✅ **Power button** - Intel laptops, mini PCs and tablets (Intel HID, virtual buttons, the chipsets' GPIO controllers)
- 🧪 **Thunderbolt / USB4** - driver included, see [below](#-thunderbolt--usb4)
- ✅ **Filesystems** - Btrfs, exFAT, NTFS (read-only)

---

## 🎮 Graphics

### ✨ What you get

**Hardware transcoding.** Plex, Jellyfin, Emby and Video Station hand video
conversion to the GPU instead of grinding the CPU. That's the reason to care.

Every build carries the same graphics drivers, backported from Linux 6.18:
`i915` and `xe` for Intel and `amdgpu` for AMD, on one graphics core from
6.18, whichever platform you run.

**Official or custom kernel?** The newest GPUs need this kernel. Synology's
official kernel keeps the older 6.5 backport of `i915` and `amdgpu` that Arc's
modules bring for it: Intel up to Core Ultra 200 (Arrow Lake) and the Arc
A-series, AMD up to RX 7000 (RDNA 3). Everything newer in the tables below,
Lunar Lake, Panther Lake, Wildcat Lake, Arc B-series, RX 9000 and Ryzen AI 300,
runs only on the custom kernel. Meteor Lake and Arrow Lake run on both, but
on different drivers: `i915` on the official kernel, `xe` on the custom one.

### 🚫 What you don't get

**A picture on a monitor.** These builds are deliberately *headless* - the
display half of the driver is left out. Plug a monitor into your card and
you'll get nothing.

This is not a bug and won't be "fixed". A NAS is a box on a shelf you reach
over the network; leaving the display code out keeps the driver smaller and
the build simpler. Use the DSM web interface.

### 🔵 Intel

| Generation | Examples | |
|---|---|---|
| Skylake → Rocket Lake | 6th–11th gen Core | ✅ |
| Alder Lake / Raptor Lake | 12th–14th gen Core | ✅ |
| Arc A-series | A310, A380, A580, A750, A770 | ✅ |
| Meteor Lake | Core Ultra series 1 | 🧪 `xe` |
| Arrow Lake | Core Ultra 200S, 200H, 200U | 🧪 `xe` |
| Lunar Lake | Core Ultra 200V | 🧪 `xe` |
| Panther Lake | Core Ultra 300 | 🧪 `xe` |
| Wildcat Lake | Core Ultra 300, Core 3 304 | ✅ `xe` |
| Arc B-series | B570, B580 | 🧪 `xe` |

> 💡 **`xe` is new.** Meteor Lake, Arrow Lake, Lunar Lake, Panther Lake,
> Wildcat Lake and the Arc B-series run on Intel's newer `xe` driver, which
> the custom kernel brings beside `i915`. Meteor Lake and Arrow Lake moved to
> it because `i915` did not start the GPU there ("iHD_drv_video.so init
> failed"); with `xe` hardware transcoding should work, but this is not yet
> confirmed on such a machine. The loaders leave the IOMMU on for these GPUs
> (no `intel_iommu=igfx_off`), which most likely kept their firmware from
> loading. `xe` also switches off the picture the BIOS left on screen, so
> there is no colourful noise once DSM loads it. Tested on a Core 3 304
> (Wildcat Lake); the others are not yet tested on real hardware. Like `i915`
> here, it is for video and compute, without display output.

### 🔀 Shared Intel graphics (SR-IOV)

Does DSM run in a virtual machine, for example on Proxmox? Then the host can
split its Intel graphics into several shares and give DSM one of them. DSM
encodes and decodes videos with it, while the host and other machines keep
theirs. DSM finds its share by itself.

- ✅ **Works with** Alder Lake-N (N95, N100), 12th to 14th gen Core, and Tiger Lake
  (11th gen in laptops and mini PCs). Tested on an N95; the others use the
  same driver code but are not yet confirmed on hardware.
- ➖ **Cannot be shared:** 10th gen and older, and Rocket Lake (11th gen desktop).
- 🔒 **Custom kernel only.** Synology's official kernel cannot use a share.
- ⏱️ **Two or more machines converting videos at once** need a longer time slice,
  set on the host. Without it, conversions fail or the pictures come out
  damaged. The [wiki](https://xpenology.tech/wiki) has the steps for Proxmox.

Passing the whole graphics unit into the machine works as well.

### 🔴 AMD

| Generation | Examples | |
|---|---|---|
| Polaris, Vega | RX 500 / Vega | ✅ |
| RDNA - RX 5000 | 5500, 5600, 5700 | ✅ |
| RDNA 2 - RX 6000 | 6400, 6500, 6600, 6700, 6800, 6900 | ✅ |
| RDNA 3 - RX 7000 | 7600, 7700, 7800, 7900 | ✅ |
| Integrated Radeon | Ryzen APUs up to Ryzen 7040 / 8040 | ✅ |
| RDNA 3.5 | Ryzen AI 300 (Radeon 800M) | 🧪 |
| RDNA 4 - RX 9000 | 9060, 9070 | 🧪 |
| Southern / Sea Islands | HD 7000, R9 200, FirePro D700 (Mac Pro 2013) | 🧪 custom kernel only |

The whole RX 6000 line works, including the 6400/6500/6600/6700 cards that
were missing until recently. RX 7000 and newer are handled by asking the card
what it is, but that is not automatic support: the card reports the version
of every block inside it, and the driver has to know each one. A single
unknown block, such as the security processor or the power manager, stops it
before the GPU is used at all.

On Phoenix (Ryzen 7040, for example the Z1) video encoding works on the 6.18
graphics core; with the older one it reset the GPU.

> 🧪 **RDNA 4 and RDNA 3.5** (RX 9000, Ryzen AI 300) are new with the 6.18
> graphics core and not yet tested on real hardware. If you have one, reports
> are genuinely useful.

### 🟢 NVIDIA

➖ **Not built into this kernel** - but that doesn't mean your card is useless.

NVIDIA cards are handled by the **DSM Nvidia Driver Package**, installed
separately in DSM rather than baked into the kernel. That package ships
NVIDIA's own proprietary driver, which can't be compiled into a kernel like
the Intel and AMD drivers are. Install it and your card is picked up there.

The package builds its driver twice: once for Synology's official kernel and
once against this custom kernel, and it installs the one that matches the
kernel you boot. Its `nvidia-drm` module (the display part, only loaded if you
enable it) is built against this kernel's 6.18 graphics core and has to match
it. So a new custom kernel needs NVIDIA payloads built for it: keep the
loader and the NVIDIA package up to date together.

> 💡 So: 🔵 Intel and 🔴 AMD → handled by this kernel, nothing to install.
> 🟢 NVIDIA → install the DSM Nvidia Driver Package.

---

## 📦 Which build do I download?

| Your machine | Build | DSM | CPU threads |
|---|---|---|---|
| 🌟 **Anything self-built up to 24 threads, Intel or AMD** | **`epyc7002`** | 7.2, 7.3, 7.4 | 24 |
| 🚀 **More than 24 threads, Intel or AMD** (Threadripper, EPYC, Xeon, big Ryzen and Core) | **`epyc7003`** | 7.4 | 128 |
| Intel Gemini Lake mini-PC | `geminilakenk` | 7.3, 7.4 | 8 |
| AMD embedded board (Ryzen V1000) | `v1000nk` | 7.3, 7.4 | 16 |
| AMD embedded board (Ryzen R1000) | `r1000nk` | 7.3, 7.4 | 16 |
| A model on Synology's `icelaked` platform | `icelaked` | 7.4 | 24 |

The thread count is Synology's own for each platform, so DSM's prebuilt
modules run against the kernel they were built for. More cores than that
still work; the kernel just uses that many.

**Unsure? Pick `epyc7002`.** It is Synology's generic x86 image and fits
almost every self-built machine. With more than 24 threads, `epyc7003` is the
one that uses them all, up to 128. Its models (such as the FS6420) need DSM 7.4,
are still marked beta in the loaders and have no Synology online services. With Arc or Arx you don't download anything:
the loader uses the build for the platform of the model you chose. In Arc you
switch between Synology's official kernel and this one under **Kernel** on the
Model step; Arx always uses the custom kernel.

---

## ⚡ Thunderbolt / USB4

The driver is Linux 6.18's, the same one arc-modules ships for the official
kernels, and it covers both vendors: Intel controllers from Thunderbolt 3 to
Thunderbolt 5 (Maple Ridge and Barlow Ridge cards, the ports of Intel CPUs up
to Panther Lake), and AMD and other USB4 hosts. PCI hotplug is built in, so
devices plugged in later show up too. Nothing to install.

🧪 **Treat it as experimental.** The driver loads and finds the controller, but
on some machines it then times out talking to it. It is not yet clear how much
of that is the hardware, the mainboard firmware, or DSM itself, so plugging a
Thunderbolt dock or enclosure in and having it work is not something to count
on.

What is worth knowing before you plan around it:

- 🔌 **Devices are accepted automatically.** DSM has no Thunderbolt
  settings, so the loader approves enclosures and docks you connect after
  the start, not only the ones the BIOS already connected.
- 💾 **Enclosures are the realistic use.** A Thunderbolt or USB4 disk enclosure
  is the case most likely to work; docks and displays are not the point here.
- ➖ **Not a supported feature.** Nobody has validated this across machines. If
  it works for you, good - it isn't something to buy hardware for yet.

---

## 🧠 Hybrid CPUs (P-cores + E-cores)

Modern CPUs often mix two kinds of core: a few fast ones and several efficient
ones. Intel calls them **P-cores and E-cores**; AMD ships fast and dense cores
(Zen 4 / Zen 4c) in the same way.

**A stock 5.10 kernel doesn't know the difference.** It treats every core as
identical and hands your heaviest job to a slow core as readily as a fast one.
On a 14th-gen Core that means single-threaded work can land on an E-core and
run noticeably slower for no reason.

✅ **These builds fix that.** The scheduler is taught each core's real speed, so
demanding work is steered onto the fast cores and background work drifts to the
efficient ones. It's automatic - nothing to configure.

### 🖥️ Which CPUs this applies to

- ✅ **Intel** - 12th gen and newer with E-cores (Alder Lake, Raptor Lake,
  Core Ultra, Core 3 304). Verified on a Core i5-14400 and a Core 3 304.
- 🧪 **AMD** - Zen 4c parts: Ryzen 3 7440U, Ryzen 5 7445U, Ryzen 5 8540U, and
  the Ryzen AI 300 series.
- ➖ **Everything else** - CPUs with only one kind of core are completely
  unaffected.

---

## 🔋 Power and CPU speed

- **Intel** - from the 6th generation on, the processor sets its own speed (HWP)
  where it can, and you choose how economical it is. Measured on an i7-7700 with
  one busy thread: 26 W without it, 22 W with the balanced setting, 9 W with the
  most economical one, which also runs slower.
- **AMD** - Ryzen 5000 and newer, Ryzen 4000 laptop processors and EPYC 7003 and
  newer do the same (CPPC).

Prefer a classic governor? Choose it in the loader, and this is switched off.

---

## 🧩 Running virtual machines on DSM

An Intel iGPU passed through to a virtual machine now hands over its complete
video BIOS table. Without it, Windows stopped the Intel driver with Code 43 or
crashed, on Ice Lake and newer.

---

## ⚠️ Known limits

- 🖥️ **No display output** - transcoding only, by design
- 🆕 **The newest GPUs need this kernel** - the official kernel stays on the
  older 6.5 graphics backport
- ➖ **No NVIDIA in the kernel** - use the DSM Nvidia Driver Package, kept up
  to date together with the loader
- 🔢 **CPU threads as Synology set them** - 8 to 128 depending on the
  platform (see [the table](#-which-build-do-i-download)). More cores still
  work, the kernel just uses that many. For more than 24 threads, use `epyc7003`.
- 📁 **NTFS is read-only** - copy from an NTFS disk, but format disks you want
  to write to as exFAT or Btrfs
- 🧪 **Unofficial** - not from Synology, not supported by them. Back up before
  flashing. Your risk.

---

### Links

- <a href="https://github.com/AuxXxilium">Overview</a>
- <a href="https://xpenology.tech/wiki">FAQ & Wiki</a>
- <a href="https://github.com/AuxXxilium/arc/releases/latest">Download</a>
