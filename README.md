# PowerVR BXM-4-64 GPU bring-up on Orange Pi Zero 3W (Armbian)

Replication log for getting the PowerVR GPU recognized (and, where possible,
accelerating) on an **Orange Pi Zero 3W** (Allwinner A733, `sun60iw2`) running
**Armbian**, based on the community bring-up documented for the near-identical
**Radxa Cubie A7A/A7S** (same SoC) by
[ayiejosh/a733-powervr-fex](https://github.com/ayiejosh/a733-powervr-fex)
(`trixie` branch, MIT-licensed patches/docs; proprietary vendor bits are not
redistributed there and are fetched from Radxa's own apt repo, same as here).

This is a log, not a tutorial — it records what was tried, what worked, what
didn't, and why, in order, so it can be verified/reproduced or corrected later.

## Target environment (this board)

| | |
|---|---|
| Board | Orange Pi Zero 3W (Xunlong) |
| SoC | Allwinner A733 (`sun60iw2`), 2×Cortex-A76 + 6×Cortex-A55 |
| GPU | Imagination PowerVR BXM-4-64 MC1 (same part as the Radxa reference) |
| OS | Armbian 26.8.1 "resolute" (Ubuntu 26.04-based, **not** Debian) |
| Kernel | `6.6.98-vendor-sun60iw2` (Armbian `vendor` kernel target for the `sun60iw2` family) |
| Kernel headers | present at `/usr/src/linux-headers-6.6.98-vendor-sun60iw2` |

## Baseline (before any changes)

- `dmesg`/`lsmod`: no gpu/mali/pvr/panfrost/imagination references at all.
- Kernel `.config`: `CONFIG_DRM_PANFROST` and `CONFIG_AW_DRM_PANFROST` both
  **unset** (not applicable — this SoC's GPU is PowerVR, not Mali; Panfrost is
  a Mali driver and does not apply here). No `CONFIG_DRM_POWERVR`/`IMG_`/`PVR`
  symbols present in the kernel config at all — the vendor kernel does not
  build the closed PowerVR module in-tree; it's expected to come from an
  out-of-tree DKMS package.
- `/dev/dri/`: only `card0` (the `sunxi-drm` display/scanout device). No
  render node.
- No `mali`/`pvr`/`powervr`/`mesa` packages installed via dpkg.
- No Radxa (or other third-party) apt sources configured; only Armbian +
  Ubuntu ports repos.

## Key divergence from the original recipe

The original repo targets **Debian 13 (trixie)** on Radxa's own kernel
build (`6.6.x-aw2511`) and gets the closed driver from Radxa's
**Debian** apt repo (`radxa-repo/a733-trixie-test` — note: still the
*testing* channel, no stable `a733-trixie` exists yet). This board runs
**Armbian on Ubuntu 26.04**, a different distro/package base, on Armbian's
own `sun60iw2` vendor kernel build (not Radxa's).

Encouragingly, the relevant source package in Radxa's repo is filed as
`aw-drivers-dkms` — a generic **Allwinner** DKMS package, not one that
special-cases Radxa's board — so the working theory is it should build
against any `sun60iw2` 6.6-line kernel headers, Armbian's included. This log
tracks whether that theory holds.

Packages used (from `https://radxa-repo.github.io/a733-trixie-test/`):
- `img-bxm-dkms_0.1.0-3_all.deb` — DKMS source for `pvrsrvkm.ko` + firmware
- `xserver-xorg-img-bxm_1.21.1-2_arm64.deb` — userspace (libVK_IMG, libEGL, etc.)

## Known hard limitation (carried over from the original findings, not yet re-verified here)

Per `a733-powervr-fex`'s `docs/FINDINGS.md`: on this closed `pvrsrvkm` driver,
a **live GPU-composited desktop deadlocks the kernel** (hard hang, requires
power-cycle) — confirmed on the Radxa Cubie A7A with the identical GPU/driver
stack. Off-screen Vulkan/GL (zink) and GPU compute are unaffected. Until/unless
this project finds a fix, we will **not** attempt a GPU-composited desktop —
only off-screen acceleration is in scope for the "graphics acceleration" goal.

---

## Log

### 1. Added Radxa's `a733-trixie-test` apt repo

```sh
version="$(curl -sL https://github.com/radxa-pkg/radxa-archive-keyring/releases/latest/download/VERSION)"
curl -sL -o /tmp/radxa-keyring.deb \
  "https://github.com/radxa-pkg/radxa-archive-keyring/releases/latest/download/radxa-archive-keyring_${version}_all.deb"
sudo dpkg -i /tmp/radxa-keyring.deb
echo "deb [signed-by=/usr/share/keyrings/radxa-archive-keyring.gpg] https://radxa-repo.github.io/a733-trixie-test/ a733-trixie-test main" \
  | sudo tee /etc/apt/sources.list.d/70-a733-trixie-test.list
sudo apt-get update
```

Worked without modification. Note: only `a733-trixie-test` exists (no stable
`a733-trixie` yet) — this is Radxa's *testing* channel. `a733-bullseye` also
exists (stable) but targets the older Debian 11 / kernel 5.15 line, which
doesn't match our kernel (6.6.x), so trixie-test is the right target here
despite being unstable upstream.

Real package name for the userspace package is
`xserver-xorg-img-bxm-1.21.1-2.deb` — the literal string `xserver-xorg-img-bxm-1.21.1-2.deb`
**is** the apt package name (not a typo/artifact of the .deb file itself).
`apt-cache policy xserver-xorg-img-bxm` (without the version/`.deb` suffix)
returns nothing; you have to use the full name.

### 2. `img-bxm-dkms` — builds clean against Armbian's own kernel headers

```sh
sudo apt-get install -y img-bxm-dkms
```

**This is the key finding for the Armbian use case: it just worked.** DKMS
built `pvrsrvkm.ko` against `/usr/src/linux-headers-6.6.98-vendor-sun60iw2`
(Armbian's own kernel headers, not Radxa's) with zero patches, zero build
errors:

```
Building for 6.6.98-vendor-sun60iw2
Building module(s)........................ done.
Installing /lib/modules/6.6.98-vendor-sun60iw2/updates/dkms/pvrsrvkm.ko
```

Confirms the working theory: since the source package is `aw-drivers-dkms`
(generic Allwinner, not Radxa-board-specific) and both Armbian's `sun60iw2`
vendor kernel and Radxa's `6.6.x-aw2511` kernel are 6.6-line Allwinner BSP
kernels, the module doesn't care which vendor built the kernel — only that
the kernel headers/version match what it's compiled against, which DKMS
handles automatically.

```sh
sudo modprobe pvrsrvkm
```

Kernel log confirms real hardware detection:
```
pvrsrvkm 1800000.gpu: sunxi_platform_init start
PVR_K: Read BVNC 36.56.104.183 from HW device registers
PVR_K: RGX Device registered BVNC 36.56.104.183 with 1 core in the system
[drm] Initialized pvr 24.2.6603887 20170530 for 1800000.gpu on minor 1
```

BVNC `36.56.104.183` exactly matches the reference repo's Radxa Cubie A7A —
confirms Orange Pi Zero 3W has the identical GPU silicon revision.

`/dev/dri/` gained `card1` (PowerVR render device) and `renderD128`, alongside
the pre-existing `card0` (`sunxi-drm` display/scanout).

**Note:** module loaded *before* firmware was installed the first time
(step 3 came after). Reloading after firmware was present
(`sudo rmmod pvrsrvkm && sudo modprobe pvrsrvkm`) is required if you install
in this order; logged a harmless `Unbalanced pm_runtime_enable!` warning on
that reload, no functional impact observed.

**Not yet verified:** persistence across a real reboot. The module has
`of:N*T*Cimg,gpu*` aliases matching the GPU's device-tree node, so it *should*
autoload via udev the same way any other DT-matched driver does — no manual
`/etc/modules-load.d` entry was needed for it to be available to `modprobe`.
To be confirmed with an actual reboot.

### 3. `xserver-xorg-img-bxm-1.21.1-2.deb` — userspace + firmware

```sh
sudo apt-get install -y "xserver-xorg-img-bxm-1.21.1-2.deb"
```

Installed cleanly, ~27.5 MB. Drops firmware at
`/lib/firmware/rgx.fw.36.56.104.183` + `rgx.sh.36.56.104.183`, and two parallel
userspace stacks (matches the "dual Mesa" pattern the reference repo
documents):
- `/usr/lib/*` — vendor GL/Vulkan/OpenCL libs (`libVK_IMG.so`, `libPVROCL.so`,
  `libGLESv2_PVR_MESA.so`, etc.) plus an Xorg driver.
- `/usr/local/lib/*` — a **second, self-contained** EGL/GLES/Vulkan/GBM stack
  (own `libvulkan.so.1.3.280`, own `libEGL`/`libGLESv2`/`libgbm`), separate
  from system Mesa.

It also dropped `/usr/share/vulkan/icd.d/img_icd.json` (Vulkan ICD manifest) —
this one thing worked out of the box for standard Vulkan loader discovery.
No equivalent OpenCL ICD manifest was included (see step 5).

### 4. Missing runtime dependencies (the real Armbian-vs-Debian delta)

This is where Armbian (Ubuntu-based, minimal server image) diverged from the
original's Debian trixie desktop-ish environment: the vendor `.so`s dlopen a
chain of small X11/xcb libraries that a typical desktop install already has,
but a bare Armbian server image does not. Diagnosed via `strace -f -e trace=openat`
on `vulkaninfo`, one missing-library failure at a time:

```sh
sudo apt-get install -y libdrm2 libx11-xcb1 libxcb-dri3-0 libxcb-present0 \
  libxcb-sync1 libxcb-dri2-0 libxcb-randr0 libxcb-shm0 libxcb-xfixes0 \
  libxcb-glx0 libxshmfence1
sudo ldconfig
```

Without these, `vulkaninfo` failed with a generic, unhelpful
`ERROR_INITIALIZATION_FAILED` / `Received return code -3 from call to
vkCreateInstance` — the loader found and opened the ICD fine, but the ICD's
internal `dlopen()` of its own WSI helper (`libpvr_mesa_wsi.so`) chain failed
silently past that point. **Symptom-vs-cause tip for reproducers:** don't trust
the Vulkan loader's error message here: run under `strace -f -e trace=openat`
and look at the last few library `openat()` calls before `+++ exited with 1 +++`
to find the actual missing `.so`.

### 5. OpenCL ICD manifest — not shipped by the vendor package, had to add it manually

`clinfo` initially reported **0 platforms** even after the fixes above. Cause:
no `/etc/OpenCL/vendors/*.icd` file existed, so the system `ocl-icd` loader
(pulled in as a dep of `clinfo`) had nothing pointing it at `libPVROCL.so`.
Fixed with:

```sh
sudo mkdir -p /etc/OpenCL/vendors
echo "libPVROCL.so.1" | sudo tee /etc/OpenCL/vendors/pvr.icd
```

(The vendor package does drop its own `/usr/lib/libOpenCL.so.1` symlink
straight to `libPVROCL.so.1`, apparently intended as an alternative to the
ICD-loader route entirely — but on this system the multiarch
`/usr/lib/aarch64-linux-gnu/libOpenCL.so.1` from `ocl-icd-libopencl1`
resolves first, so the ICD loader path is the one that actually matters here.)

### Result: GPU fully recognized at both Vulkan and OpenCL level

```
$ vulkaninfo --summary
GPU0:
	deviceName         = PowerVR B-Series BXM-4-64 MC1
	driverName         = PowerVR B-Series Vulkan Driver
	driverInfo         = 24.2@6603887
	apiVersion         = 1.3.277
	conformanceVersion = 1.3.8.1

$ clinfo
Number of platforms     1
  Platform Name         PowerVR
  Platform Vendor       Imagination Technologies
  Platform Version      OpenCL 3.0
```

Both driver/firmware versions (`24.2@6603887`, BVNC `36.56.104.183`) are
identical to the reference repo's numbers on the Radxa Cubie A7A — this is
the same GPU/DDK combination, just on Armbian instead of Debian, with a
different set of missing userspace dependencies to fill in.

**Primary goal (GPU recognized) — achieved**, with zero kernel-side patching
needed (unlike the original recipe's PRIME-import patch, not yet required for
this stage — that's specifically needed for zink/kmsro buffer sharing, which
is the next step toward the secondary "graphics acceleration" goal).

### 6. Execution smoke test — `clpeak` (real OpenCL compute, not just enumeration)

`vkcube` couldn't be used headless (this build of `vulkan-tools` requires a
WSI surface — xcb/xlib/wayland/display — and the board has no compositor
running; forcing one is explicitly out of scope, see the kernel-deadlock
note above). Used `clpeak` instead: pure off-screen OpenCL compute, no
display/WSI involved at all, so it can't hit that failure class.

```sh
sudo apt-get install -y clpeak
clpeak
```

First run took a couple of minutes with no output before results appeared —
that's the PowerVR OpenCL kernel compiler doing first-time shader compilation
(confirmed not a hang: the process was in `S` (interruptible sleep), actively
consuming CPU/RAM, not `D`-state/blocked). Full results:

```
Platform: PowerVR
  Device: PowerVR B-Series BXM-4-64
    Driver version  : 24.2@6603887 (Linux ARM64)
    Compute units   : 1
    Clock frequency : 600 MHz

    Single-precision compute (GFLOPS): float 19.06 / float4 35.68 / float16 28.25
    Half-precision compute (GFLOPS):   half  18.98 / half4  35.91 / half16 28.30
    Integer compute (GIOPS):           int   18.92 / int4   18.74 / int16  18.16
    Global memory bandwidth (GBPS):    float4 5.15
    Transfer bandwidth (GBPS):         enqueueWriteBuffer 3.86
exited with code 0
```

**The GPU executes real kernels and produces real numbers — this is the
proof, not just enumeration, that the primary goal (GPU recognized *and
working*) is done.**

One thing worth flagging, not yet investigated: `Clock frequency : 600 MHz`
matches the kernel log's `warning: default clk_rate is NOT set in DTS, set it
to default:600000000` from step 2 — i.e., there's no GPU frequency scaling
configured in Armbian's device tree for this board, so it's running at a
fixed conservative default. The reference repo's Radxa board reports a
firmware-capped max around ~1716 MHz. Getting DVFS/a higher fixed clock
working is a separate, unstarted piece of work — flagged here, not solved.

### Comparison to the reference repo's numbers

Both are the same silicon (BVNC `36.56.104.183`) and same closed DDK
(`24.2@6603887`), so the *driver/firmware* findings transfer directly; the
*performance* numbers don't — the reference repo's GEMM/Whisper benchmarks
were measured at 1.008 GHz, ~1.7x this board's clocked 600 MHz, so raw
throughput isn't comparable without first addressing the clock-rate gap
above.

---

### 7. Off-screen GL via zink — attempted, blocked by a Mesa-version regression (not an Armbian issue per se)

**7a. Applied the DRM-PRIME import kernel patch.** Dry-run clean, applied clean:

```sh
SRC=/usr/src/img-bxm-dkms-0.1.0-3/img-bxm/linux/rogue_km/services/server/env/linux
cd "$SRC" && sudo patch -p1 < ~/gpu-bringup/a733-powervr-fex/kernel/pvrsrvkm-drm-prime-import.patch
```

**7b. Build path in the reference README doesn't match this package version.**
`kernel/README.md` says the build dir is
`img-bxm-dkms-<ver>/img-bxm/build/linux/sunxi_linux` — doesn't exist in
`0.1.0-3`. The real path (confirmed from the package's own `dkms.conf`) has an
extra `linux/rogue_km/` segment:
`img-bxm-dkms-<ver>/img-bxm/linux/rogue_km/build/linux/sunxi_linux`. Rebuilt
through DKMS itself instead of a manual `make` invocation (cleaner — patched
source stays tracked, future kernel-upgrade rebuilds stay patched too):

```sh
sudo dkms build img-bxm-dkms/0.1.0-3 --force
```

**7c. First rebuild attempt failed — a real GCC-version incompatibility, not
a patch bug.** Ubuntu 26.04 ships GCC 15.2.0; the patch was validated against
Debian trixie's GCC 14.2.0. GCC 15's `-Wstringop-overread` (promoted to an
error by the kernel build's `-Werror`) correctly flags the patch's call to
`PhysmemCreateNewDmaBufBackedPMR(..., sizeof("gemprimeimport"),
"gemprimeimport", ...)`: the callee's prototype declares that parameter as a
fixed `IMG_CHAR[DEVMEM_ANNOTATION_MAX_LEN]` (64-byte) array, but the actual
argument is a 15-byte string literal — a genuine potential overread if the
callee ever copies the full declared width, which GCC 15 now catches and
GCC 14 didn't.

**Fix applied** (in `services/server/env/linux/physmem_dmabuf.c`, on top of
the reference patch): replaced the raw string literal with an actual
`static const IMG_CHAR aszAnnotation[DEVMEM_ANNOTATION_MAX_LEN] = "gemprimeimport";`
buffer, so the real object size matches what the callee's signature claims —
same annotation string, no functional change, just an honestly-sized buffer:

```c
static const IMG_CHAR aszAnnotation[DEVMEM_ANNOTATION_MAX_LEN] = "gemprimeimport";
/* ... */
eError = PhysmemCreateNewDmaBufBackedPMR(
             psDevNode->apsPhysHeap[PVRSRV_PHYS_HEAP_EXTERNAL],
             psAttachment, PhysmemDestroyDmaBuf, uiFlags,
             psDmaBuf->size, 1, 1, &ui32MappingTable,
             sizeof(aszAnnotation), aszAnnotation, &psPMR);
```

Rebuilt clean after this fix, `sudo dkms install img-bxm-dkms/0.1.0-3 --force`,
reloaded the module — BVNC/DRM init log identical to before, Vulkan and
OpenCL re-verified working (no regression from the patch).

**7d. The actual blocker: Ubuntu 26.04's system Mesa (26.0.8) is newer than
the reference's Mesa 25.0.7, and zink's requirements changed.** Installed
`libgl1-mesa-dri libegl-mesa0 mesa-vulkan-drivers` (none were present —
another Armbian-vs-Debian-desktop delta, this is a bare server image).
Attempted the documented recipe:

```sh
LD_LIBRARY_PATH=/lib/aarch64-linux-gnu:/usr/lib/aarch64-linux-gnu \
LIBGL_DRIVERS_PATH=/usr/lib/aarch64-linux-gnu/dri \
GALLIUM_DRIVER=zink MESA_LOADER_DRIVER_OVERRIDE=zink \
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/img_icd.json \
EGL_PLATFORM=surfaceless eglinfo
```

Result: `MESA: error: Zink requires the nullDescriptor feature of KHR/EXT
robustness2.` — a **different** failure than the reference documents
(`geometryShader=false` unsupported). Mesa 26's zink now hard-requires
`robustness2.nullDescriptor`; per the reference's own `FINDINGS.md`,
`robustness2` was already and always a **permanent gap** the closed PowerVR
blob never had — even *with* their feature-strip layer faking
`geometryShader`, they list `robustness2` among the un-fixable real gaps.
Mesa 25.0.7's zink evidently tolerated its absence; Mesa 26.0.8's doesn't.

**Also checked, for completeness:** Mesa's own *open-source* PowerVR Vulkan
driver is now packaged in Ubuntu 26.04 (`powervr_mesa_icd.json` →
`libvulkan_powervr_mesa.so`, since this Mesa release includes the upstream
`pvr` driver work covered by the Linux 7.3 promotion, see research earlier
in this session). Tested in isolation
(`VK_ICD_FILENAMES=.../powervr_mesa_icd.json`, env passed correctly through
`sudo bash -c '...'` — a plain `VAR=val sudo cmd` silently drops the var
under `env_reset`, a red herring in an earlier test here): **fails to
enumerate any device** (`setup_loader_term_phys_devs: Failed to detect any
valid GPUs`). Confirms `FINDINGS.md`'s prediction exactly: the open driver
targets the mainline `powervr` DRM UAPI, our kernel only implements the
closed `pvrsrvkm` bridge UAPI, so the open Vulkan driver has nothing to bind
to on this kernel. Not a path forward until the kernel side has mainline
`drm/imagination` support (per the earlier `orangepi-gpu-exp` research: needs
kernel 6.16+, we're on a 6.6-line vendor BSP).

**Where this leaves off-screen GL:** the DRM-PRIME kernel patch is applied
and working (necessary but not sufficient). The remaining blocker is
userspace-only: the reference repo's custom "feature-strip" Vulkan implicit
layer (fakes `geometryShader=true`, strips it at `CreateDevice`) is
**described but its source was never published** in the repo, and even
having the original wouldn't be sufficient now — Mesa 26 additionally needs
`robustness2.nullDescriptor` faked, a requirement the original layer never
had to handle. Closing this gap means either (a) writing an equivalent (and
extended) Vulkan override layer from scratch, or (b) pinning/building an
older Mesa (~25.0.7) to match the reference exactly. Neither attempted yet —
scoping/effort checkpoint with the user before proceeding.

### 8. Wrote an independent Vulkan feature-strip layer — off-screen GL via zink now works

Since the reference's own layer was undocumented (source never published) and
Mesa 26 needs more faked than the reference's Mesa 25.0.7 ever did (see §7d),
wrote an original implementation from scratch:
`~/gpu-bringup/vk-feature-strip/vk_layer_pvr_strip.c` (~300 lines, standard
Vulkan implicit-layer trampoline pattern — `vkNegotiateLoaderLayerInterfaceVersion`,
instance/device dispatch chaining via `VkLayerInstanceCreateInfo`/
`VkLayerDeviceCreateInfo`, no dependency on internal loader headers beyond the
public `vk_layer.h`/`vulkan.h`).

**What it does:**
- `vkGetPhysicalDeviceFeatures`/`Features2`/`Features2KHR`: after calling the
  real driver, overwrites `geometryShader = VK_TRUE` and, if a
  `VkPhysicalDeviceRobustness2FeaturesKHR` struct is present in the `pNext`
  chain, sets `nullDescriptor = VK_TRUE`.
- `vkEnumerateDeviceExtensionProperties`: appends a synthetic
  `VK_EXT_robustness2` entry — the real driver doesn't expose this extension
  *at all* (confirmed in §7d), so this isn't just overriding a feature flag,
  it's fabricating the extension's existence entirely.
- `vkCreateDevice`: strips both fakes back out before calling the real
  driver — removes `VK_EXT_robustness2` from the enabled-extensions list,
  clears `geometryShader` in `pEnabledFeatures` (legacy path) and in any
  `VkPhysicalDeviceFeatures2`/`VkPhysicalDeviceRobustness2FeaturesKHR` in the
  `pNext` chain — so the real closed driver is never actually asked to
  enable a feature it doesn't have. The app's own structs are mutated only
  for the duration of the call, then restored.
- Entirely inert unless `PVR_FAKE_GS=1` is set — never affects a Vulkan app
  that doesn't opt in.
- Known limitation (documented, not fixed): single global instance/device
  state, not a real per-handle dispatch map — correct for the single-instance
  off-screen test tools this was built for, not general-purpose-safe for
  multi-instance applications.

**First attempt at activation failed silently** — installed the manifest
into `/usr/share/vulkan/implicit_layer.d/` relying on the JSON's
`enable_environment` field. The loader found the manifest
(`VK_LOADER_DEBUG=all` confirmed `Found manifest file`) but never inserted
the layer into the chain. Root cause: the reference's own recipe was never
actually relying on `enable_environment` auto-detection — its
`VK_INSTANCE_LAYERS=VK_LAYER_PVR_strip` env var (right there in
`zink-trixie.md`'s recipe, initially misread as just "how the layer's
activation is scoped") is a **force-enable**, bypassing `enable_environment`
entirely. Switched to the reference's actual approach — `VK_LAYER_PATH`
pointing at the layer directory + `VK_INSTANCE_LAYERS=VK_LAYER_PVR_strip` —
and it activated immediately, confirmed via `vulkaninfo` showing the layer's
description banner and both `geometryShader = true` and
`VkPhysicalDeviceRobustness2FeaturesEXT.nullDescriptor = true`.

**zink off-screen GL now works:**

```sh
sudo bash -c '
PVR_FAKE_GS=1 \
VK_LAYER_PATH=/home/david/gpu-bringup/vk-feature-strip \
VK_INSTANCE_LAYERS=VK_LAYER_PVR_strip \
LD_LIBRARY_PATH=/lib/aarch64-linux-gnu:/usr/lib/aarch64-linux-gnu \
LIBGL_DRIVERS_PATH=/usr/lib/aarch64-linux-gnu/dri \
GALLIUM_DRIVER=zink MESA_LOADER_DRIVER_OVERRIDE=zink \
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/img_icd.json \
eglinfo'
```

```
OpenGL compatibility profile renderer: zink Vulkan 1.3(PowerVR B-Series BXM-4-64 MC1 (IMAGINATION_PROPRIETARY))
OpenGL compatibility profile version: 2.1 Mesa 26.0.8-1ubuntu0.3
```

Real GPU device in the renderer string, not `llvmpipe` — confirms zink is
actually driving the PowerVR hardware.

**Proved it renders, not just creates a context**: no packaged GL benchmark
was available (`glmark2`/`glmark2-es2` aren't in Ubuntu 26.04's repos), so
wrote a minimal off-screen GLES2 test
(`~/gpu-bringup/vk-feature-strip/gles_offscreen_test.c`): draws a solid red
triangle into a pbuffer via EGL, reads back all 64×64 pixels, and checks the
triangle silhouette against the clear color.

First run **failed** — center pixel came back `[255,255,255,255]` (white,
not red) and the corner came back with `alpha=0` instead of the requested
clear alpha of `255`. Cause: the EGL config chosen by `eglChooseConfig`
without explicitly requesting `EGL_ALPHA_SIZE`/`EGL_DEPTH_SIZE`/
`EGL_STENCIL_SIZE` picked something zink's readback path handled
inconsistently on this driver. Fixed by requesting an explicit
`EGL_ALPHA_SIZE=8, EGL_DEPTH_SIZE=0, EGL_STENCIL_SIZE=0` config — after that,
clean correct output:

```
64x64 framebuffer, downsampled ('R'=red-dominant, '.'=near-black, '?'=other):
................
................
.......R........
.......RR.......
......RRR.......
......RRRR......
.....RRRRR......
.....RRRRRR.....
....RRRRRRR.....
....RRRRRRRR....
...RRRRRRRRR....
...RRRRRRRRRR...
..RRRRRRRRRRR...
..RRRRRRRRRRRR..
.RRRRRRRRRRRRR..
................
blocks: red=91 black=165 other=0
center pixel (expect red ~[255,0,0,255]):   [255,0,0,255]
corner pixel (expect black ~[0,0,0,255]):   [0,0,0,255]
PASS: real GPU-rendered pixels read back correctly
```

A correctly-shaped triangle, exact expected colors, zero `?` (unexpected)
blocks — this is real GPU-rendered, pixel-verified output, the same standard
of proof as the reference's own "green triangle → FBO → readback: correct
pixels" verification method, just implemented independently since their test
code wasn't published either.

**Off-screen GL acceleration — now achieved, not just Vulkan/OpenCL.**

## Status vs. the two stated goals

- **Primary — GPU recognized: done and proven.** Kernel module loads cleanly
  against Armbian's own headers, device nodes present, both Vulkan and
  OpenCL enumerate the real device, and a real compute workload (`clpeak`)
  executes and returns real numbers (~35 GFLOPS fp32).
- **Secondary — graphics acceleration: done and proven, off-screen.** Vulkan
  and OpenCL compute acceleration work. Off-screen OpenGL via zink also
  works now — closing that gap needed an original Vulkan feature-strip
  layer (the reference's own equivalent was described but never published
  as source, and Mesa version drift meant even having it wouldn't have been
  enough — see §7–8), which was written, debugged, and verified with a
  pixel-readback test proving real GPU-rendered output. **Not attempted, by
  design:** a live GPU-composited desktop — the reference's identical
  GPU/driver combination reproducibly deadlocks the kernel under a live
  compositor (confirmed in their `docs/FINDINGS.md`, not re-tested here on
  purpose, since the failure mode is a hard hang requiring physical
  power-cycle). Off-screen is the ceiling on this closed driver regardless
  of distro; nothing found here suggests Armbian changes that story.

## What's genuinely new here vs. the reference repo

Beyond the distro/kernel porting work (the actual point of this log): two
things exist now that don't exist upstream —
1. A working GCC-15-compatible version of the `pvrsrvkm` DRM-PRIME patch
   (§7c) — the original patch as published doesn't build on current
   Ubuntu/Debian-testing-era toolchains. Saved as a standalone diff at
   `patches/gcc15-stringop-overread-fix.patch` (applies on top of the
   reference's own `kernel/pvrsrvkm-drm-prime-import.patch`).
2. A published, working Vulkan feature-strip layer implementation (§8) —
   the reference repo has only ever described this component, never shipped
   it. Both are original code in `~/gpu-bringup/vk-feature-strip/` and the
   patched source diff, MIT-equivalent in spirit to the reference's own
   license, meant to be reproducible/citable the same way.

## Reproducing this from scratch — condensed step list

1. Add Radxa's `a733-trixie-test` apt repo (§1).
2. `sudo apt-get install -y img-bxm-dkms "xserver-xorg-img-bxm-1.21.1-2.deb"` (§2–3).
3. Install the missing runtime deps (§4) and the OpenCL ICD manifest (§5).
4. Apply the DRM-PRIME patch with the GCC-15 fix from §7c, rebuild via
   `dkms build/install img-bxm-dkms/0.1.0-3 --force`, reload the module.
5. Install `libgl1-mesa-dri libegl-mesa0 mesa-vulkan-drivers libgles2-mesa-dev libegl-dev libvulkan-dev`.
6. Build `~/gpu-bringup/vk-feature-strip/` (`gcc -shared -fPIC -fvisibility=hidden -O2 -o libVkLayer_PVR_strip.so vk_layer_pvr_strip.c`).
7. Run any off-screen Vulkan/GL app with the full env block from §8
   (`PVR_FAKE_GS=1`, `VK_LAYER_PATH`, `VK_INSTANCE_LAYERS`, the zink env
   vars, `VK_ICD_FILENAMES` pointed at `img_icd.json`).
