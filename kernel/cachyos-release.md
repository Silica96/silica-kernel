## CachyOS Linux 7.3.8-1

Based on Linux 7.3.8
Previous release: `cachyos-7.3.7-2`

### Changes since `cachyos-7.3.7-2`

- Rebased to upstream: `7.3.7` → `7.3.8`
- Updated branch: **7.3/cachy**
    - `+` block: return early when the elevator doesn't change
    - `+` ftrace: Speed up module enable by binary searching module symbols
    - `+` sched/fair: Avoid redundant updates for unchanged default slices
- Updated branch: **7.3/hdmi**
    - `+` drm/amd/display: Drop the unconditional FreeSync VCP code check
- Updated branch: **7.3/zram**
    - `+` zram: allocate bounce buffer for spanning objects
    - `+` zram: borrow idle decompression streams in exclusive mode
    - `+` zram: introduce shared decompression streams
    - `-` zram: use rw_semaphore for decompression streams

### Applied branches

#### 7.3/zram
- `e823a1bcdce33` zram: fix idle age_sec underflow in idle_store()
- `9be086eef4429` zram: remove unreachable kernel_read_file_from_path() return check
- `b77fba3e5f562` zram: convert to SG-list zsmalloc object read API
- `5afe50dfe24c6` zram: fix short reads from block_state
- `d30d52920a735` zram: prefix backends printk-s
- `d1b78bc5e3571` zram: remove debugfs entry on init failure
- `88d502378e50f` zram: zstd: do not allocate empty C/D-dictionaries
- `ba6f28d1807c1` zram: lz4hc: pre-initialize dictionary stream in setup_params
- `1b1ac1e19e6cd` zram: lz4: use LZ4_decompress_safe_usingDict()
- `bb5add5e24b50` zram: lz4hc: use LZ4_decompress_safe_usingDict()
- `04785e03d6109` zram: zstd: do not use kvzalloc() for zstd allocations
- `5b89f7a2f606b` zram: reset writeback state in zram_reset_device()
- `d01d096e7f0ac` zram: split zcomp into separate R/W streams
- `f23c93f7bb4f1` zram: introduce shared decompression streams
- `ca0aaf9fe10f1` zram: allocate bounce buffer for spanning objects
- `fbd60105b144c` zram: borrow idle decompression streams in exclusive mode
- `945fb56938c19` zram: use a singleton compression context for recompression

#### 7.3/vesa-dsc-bpp
- `0a5931ca6469d` drm/edid: rename VESA block parsing functions to more generic name
- `fbe9642e3c5db` drm/edid: prepare for VESA vendor-specific data block extension
- `3fd9535e387dc` drm/edid: MSO should only be used for non-eDP displays
- `05b31ff1e2938` drm/edid: parse DSC DPP passthru support flag for mode VII timings
- `4feb8846971a8` drm/edid: for consistency, use mask everywhere for block rev parsing
- `a31c553092007` drm/edid: parse DRM VESA dsc bpp target
- `fd92f73b68729` drm/amd: use fixed dsc bits-per-pixel from edid
- `cd17013dd190e` drm/amdgpu: dsc: Fix max_qp limits to match VESA DSC 1.1 spec

#### 7.3/t2
- `8ca5749a781f1` Add t2bce driver stack
- `81f0b75907f57` Integrate t2bce driver stack
- `371178af46127` i915: 4 lane quirk for mbp15,1
- `0c539c32df885` apple-gmux: allow switching to igpu at probe
- `606639f7c60a3` treewide: add backend for macsmc
- `aeffbf4e59d46` platform/x86: add backend for macsmc in intel macs using ACPI
- `47682119bb9a0` watchdog: add driver for apple smc
- `f8cc5cc3c7064` iio/light: add new driver for macsmc
- `5d0829f0ff74c` iio/accel: add driver for apple SMS
- `193e39ddb923e` leds: add support for macsmc kbl
- `852a10500fc0f` rtc: add support for x86 macs in macsmc-rtc
- `934e144d2914f` treewide: Add a flag to detect the Apple T2 chip
- `baeabf76ccaa0` treewide: disable other rtc's in t2 macs
- `86fa08e5741b3` power/supply: add support for x86 macs in macsmc-power
- `56056e95d01cb` acpi: disable battery and adapter for x86 apple machines
- `36fef00bc5374` hwmon/macsmc: add more types
- `b5718fc7e5df5` hwmon: add support for x86 macs in macsmc-hwmon
- `7c2091f18ce82` HID: add device IDs for Apple SPI HID devices
- `dbbb1340979ba` HID: add HOST vendor/device IDs for Apple MTP devices
- `ac97f7d399cfd` HID: core: Handle HOST bus type when announcing devices
- `4942a4d1f3881` HID: Bump maximum report size to 16384
- `be9cc0a436bda` HID: apple: Bind Apple silicon SPI devices
- `de7089ee38af4` HID: apple: Bind to HOST devices for MTP
- `74ef1b8ea9387` DO NOT MERGE: HID: apple: Add fnmode which ignores function keys
- `31d31dcfa3c42` HID: magicmouse: use a define of the max number of touch contacts
- `2624a894e9c93` HID: magicmouse: use struct input_mt_pos for X/Y
- `a244f3c65b295` HID: magicmouse: use ops function pointers for input functionality
- `644d419cb8a43` HID: magicmouse: add support for Macbook trackpads
- `bb06a45b37cb5` fixup! HID: magicmouse: add support for Macbook trackpads
- `94d2f4439f65f` HID: magicmouse: Add MTP multi-touch device support
- `0df621073f733` HID: magicmouse: Add .reset_resume for SPI trackpads
- `f236a0ccce354` HID: magicmouse: Handle touch controller resets on SPI devices
- `faa5cab6ac27d` HID: magicmouse: Query device dimensions via HID report
- `b3ccbe902efc0` WIP: HID: transport: spi: add Apple SPI transport
- `d74661ee77f1e` soc: apple: Add DockChannel driver
- `e140522193c1e` HID: Add Apple DockChannel HID transport driver
- `2b34cb34f27fc` soc: apple: Add RTKit helper driver
- `f5b03a02a346e` HID: apple: ignore the trackpad on T2 Macs
- `ecdae0340ae06` HID: magicmouse: Add support for trackpads found on T2 Macs
- `35d48fe55d9b8` HID: appletb-kbd: add option to switch default layer on double pressing fn key
- `fe96b1d49e236` The driver has no USB power management callbacks, so the USB core unbinds it before system suspend and binds it again on resume. The DRM device is unregistered and registered again on every suspend and resume cycle, userspace driving the Touch Bar through it (such as tiny-dfr) loses its device, and the Touch Bar stays dark after resume.
- `413015ca6ea49` drm/amd/pm: Fix boot problems in 5300
- `7a299f84e812a` drm/i915/fbdev: Discard BIOS framebuffers with mismatched dimensions
- `ce52724a735e7` amdgpu: add support for 5K
- `e6c2a1c2d7e9c` ACPI: x86: Apple T2 systems need early CPU offlining
- `ecfe82782e438` Bluetooth: hci_event: strip Broadcom vendor bits from legacy adv report type
- `0a0274c84af28` wifi: brcmfmac: Improve D3 substate entering timeout handling
- `114613f2096da` fix
- `8ddc5b98fcc6a` platform/x86: macsmc-acpi: fall back to polling on missed interrupt
- `f3954d2a164ef` mfd/macsmc: add ioctl to access smc keys
- `a6fe0dcf579d6` hwmon: macsmc: use descriptive names for power zone sensors
- `aee74afff4c30` vga_switcheroo: Defer probe of display devices on T2 Macs
- `b5b0300cdf3d8` platform/x86: macsmc: restrict the ACPI SMC stack to T2 Macs

#### 7.3/snd-codecs
- `9d043d31363d4` Sound support for the Samsung Galaxy Book 4
- `53e43a1b7c9fc` Rename model number of Book4 360 and Book4 Pro
- `8c788eb17d5f2` Added fixup model
- `18fb769463177` Typo: Book 4 360 was a Book 4 Pro 360
- `7b541b30743e3` Added Galaxy Book 5 and removed duplicated line
- `8de4bf835ccec` Added support for Book4 Pro 16-inch and Book4 Ultra
- `e3732ab14f2d6` Put the new biquads from the official Samsung firmware in the firmware blob
- `eec9fb473ef79` hda/max98390: Remove unused variables

#### 7.3/sched
- `c0606860890da` sched/eevdf: Ensure that vprot will never go above a min slice
- `78c4ec7aa4e03` sched/eevdf: Align update_protect_slice to set_protect_slice
- `5901bea244607` sched/eevdf: Handle more short slice waking cases
- `7107dcbd03dc5` sched/fair: Reset NUMA fault locality after scan period update
- `8ac89a7ed293b` sched/cputime: Don't account idle time twice after dyntick-idle
- `1d1df75336dcf` sched/cache: Avoid publishing partial LLC utilization

#### 7.3/hdmi
- `4dd838d6ff773` drm/amd/display: Add 2.1 FreeSync support for AMD VSDB EDID Block
- `6d6e0dc87bc58` drm/edid: parse HDMI 2.1 gaming (ALLM/VRR) capabilities from HF-VSDB
- `ba5f518c11f66` drm/amd/display: Add HDMI 2.1 VRR support from HF-VSDB
- `39c2bf2f3172c` drm/amd/display: Enable HDMI ALLM for Gaming-VRR
- `d115480b26745` drm: Add passive_vrr properties for passive/desktop VRR
- `595c33035d41f` drm/amd/display: Use passive_vrr properties in amdgpu
- `43e40ab66cc02` drm/amd/display: Keep FreeSync for HF-VSDB VRR sinks in MCCS fallback
- `e7b9f96d1131a` drm/amd/display: Keep HF-VSDB VRR when the FreeSync VCP check runs
- `610d8a3df27a5` drm/amd/display: Drop the unconditional FreeSync VCP code check

#### 7.3/fixes
- `90bbd26b339ba` x86/cpu/amd: Don't clear RDSEED32 bit on znver5
- `b40db0636a10c` drm/i915/rc6: Disable RC6 for InfinityBook Pro Gen8
- `6a9eecd1e0454` drm/i915/rc6: Add another Boardname to "Disable RC6 for InfinityBook Pro Gen8"
- `a4abf4b654675` Add BT support for PRIME B650M-A AX6 II motherboard
- `4389686c4f57c` bluetooth: btusb: Add VID/PID 13d3:3625
- `d6daf7b093d21` sched/fair: do not scan twice in detach_tasks()
- `002485ba384f8` sched/core: Make finish_task_switch() and its subfunctions always inline
- `686966b053a97` USB: core: sanitize string descriptors against C0 control characters
- `f43a13063e61d` i2c: Force ASUE140D touchpad i2c freq to 100khz
- `4e1e882247c99` wifi: iwlwifi: mld: skip TX when firmware is dead
- `5b5fe41dc868c` sof: Add quirk for Dell XPS 13 DX13260
- `0c24cdda312dd` Revert "drm/gud: validate TV mode names before creating enum property"
- `3e7a80ffb585a` mm/slub: refill prefilled sheaves from the barn
- `c3d73970544df` drm/i915/dp: On DPCD init wake the DPRx for eDP
- `de1dd46175a9b` HID: logitech-hidpp: read G920 force feedback config before hid_connect()
- `4e48bd10fb227` usb: pci-quirks: always assert xHCI OS ownership
- `ce9fe1cd3ac01` HID: playstation: Ignore DualSense Bluetooth audio reports as input
- `7149b9350136e` kbuild: AutoFDO: Disable Profi (-fno-sample-profile-use-profi)
- `a775ce6373535` drm/amd/pm: Fix SMU messages after system resume for smu 11.0.x
- `ed6c4ff6bab4a` ALSA: hda/realtek: Fix regression on Lenovo Legion 16IRX9H
- `b07fde386db02` Bluetooth: btusb: Add Realtek RTL8821CE device 13d3:3558
- `25b5fab390b7f` x86/cpu/amd: Fix unterminated string in RDSEED32 warning

#### 7.3/cachy
- `e4cd5992b0dee` add sysctl to allow disabling unprivileged CLONE_NEWUSER
- `ad9d051f344c8` Kconfig: Add CONFIG_CACHY
- `fca30f3a18183` Kconfig.hz: Add additional timer frequency options
- `96164dfbed0f8` mm: Increase VM_READAHEAD_PAGES to 256K
- `4aeb2fc3ebf7e` CACHY: mm/vmscan: Increase vm_swappiness to 100
- `20b5544262ae3` CACHY: sched/fair: Tweak EEVDF for interactivity
- `12d17b523d3a3` Kconfig: Restore CONFIG_OPTIMIZE_FOR_PERFORMANCE_O3
- `6f2b05b719d8d` kbuild: Add GCC SMS-based modulo scheduling
- `16acc33ed0040` drivers/pci: Add ACS override support
- `1e648d759270a` Input: evdev - use call_rcu when detaching client
- `ab9b9962958a0` CACHY: Enable background reclaim of hugepages
- `c5f1297f1c0ee` CACHY: Disable watermark boosting by default
- `798ce5a82e1aa` CACHY: Disable proactive compaction by default
- `b194f335960a0` drm/amd: Move AMD_PRIVATE_COLOR to Kconfig
- `930f739a02024` CACHY: v4l2-core: add v4l2loopback
- `85b1ee1995bde` intel-pstate: Implement "enable" parameter
- `805e4301cae00` scsi: Add VHBA driver
- `ec5a84851c818` Kconfig.preempt: Remove CONFIG_EXPERT dependency from PREEMPT_RT
- `71e9c134e71f9` arch/x86: Add x86_64 ISA and Zen4 compiler optimizations
- `78df04208d2bb` CACHY: Disable split lock mitigation by default
- `1c3acc6c8c74c` linux7.1-rc1-ADIOS-3.2.0
- `e8ab2c2dba61a` CACHY: Use BFQ for SQ devices and mq-deadline for MQ devices
- `84c961d307410` ACPI: processor: Disable bus master check for AMD
- `5424f3c6cb14f` tag-release: Add script to easier create a release and tag
- `fca1898e05b79` tag-release: Update script to include commits from branches
- `da24f26ca8ee9` tag-release: Move tarball to pkgbuilds dir for naim
- `ad38870256bcb` CACHY: mm: lru-gen: Protect the working set of the last 100 jiffies
- `c9c787be66d0d` kbuild: add resolve_btfids to pacman PKGBUILD
- `3e74873bddcf4` tag-release: Update script
- `8f28aedefce36` Kbuild: Enable LLVM machine pipeliner
- `1f1f7071f51dd` tag-release: Update script
- `2ced65838b776` readdir: add unlikely hint on len check
- `5f3e9d4f9a4c2` sched/core: add some branch hints based on gcov analysis
- `74bf4e66d0c4e` tag-release.sh: GPG-sign release tarballs before upload
- `d99eae941015a` tag-release: Update to include .0
- `6eaae2635d393` list: Mark some functions as __always_inline
- `661ebafdadd7e` 7.2-rc1-poc-selector-v2.6.3
- `6936583cfc282` mm/swap_state: Disable swap-in readahead
- `d77c58de78815` x86: implement tsc=directsync for systems without IA32_TSC_ADJUST
- `dd199fccf5268` x86: touch clocksource watchdog after syncing TSCs
- `63239e08d7ef2` x86: save/restore TSC counter value during sleep/wake
- `9d04311179f07` x86: only restore TSC if we have IA32_TSC_ADJUST or directsync enabled
- `e5c2a5fd8c3a7` x86: don't check for random warps if using direct sync
- `f9012d5b12201` x86: revert extra time added to check for tsc wraps
- `10aa506a7d0ff` iosched-7.3: update ADIOS to 3.3.0
- `52dc9bb47a1bd` fixup! iosched-7.3: update ADIOS to 3.3.0
- `db7c39dabd6e0` PCI: Add Intel remapped NVMe device support
- `962bee17a9d7d` rust: Allow BTF generation with Rust + LTO
- `f2bd287ff236c` fixup! drivers/pci: Add ACS override support
- `852ded6b31bab` Revert "7.2-rc1-poc-selector-v2.6.3"
- `fbd9d3c8f13cf` kbuild: rust: support stabilized flag `-Cprofile-sample-use` for Rust >= 1.100
- `b3c273cd7b100` sched/fair: Avoid redundant updates for unchanged default slices
- `4077d70402679` block: return early when the elevator doesn't change
- `97a8b1974b07c` ftrace: Speed up module enable by binary searching module symbols

#### 7.3/bbr3
- `5b121d2f9e4f7` tcp/bbr3: add BBRv3 congestion control
- `a52f724cc56d9` bbr: Fix bbr name to bbr3

#### 7.3/amd-iommu
- `f5ec5d9476c43` iommu/amd: Do not request ACS when IOMMU is not going to be initialized
- `f6e14328620ef` iommu/amd: Disallow implicit START_STATE => IVRS_DETECTED transition
- `567e74ce4dfde` iommu/amd: Remove ad-hoc checks that are never true
- `bf5bdfd1f8d4a` iommu/amd: Force identity mode for selected GPUs only
- `15d5b3027d9f8` iommu/amd: Refactor device probe and capability initialization
- `5b33c19a31c08` iommu/amd: Remove iommu_ignore_device()
- `622384f54a841` iommu/amd: Fail probe on ATS configuration failure
- `f4eab1f88f792` iommu/amd: Move GA log allocation to init
- `108657f24706d` iommu/amd: Fix leak of data->entry in irq_remapping_alloc() error path
- `6e87850d1a8f3` iommu/amd: Add PerfOpt IOMMU performance optimization support
- `e74db71a35307` drm/amdgpu: Enable PerfOpt IOMMU perf optimization when GPU in identity domain
- `cf18d488df9d7` Revert "iommu/amd: Force identity mode for selected GPUs only"

