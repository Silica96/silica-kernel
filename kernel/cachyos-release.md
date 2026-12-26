## CachyOS Linux 7.4.0-3

Based on Linux 7.4.0
Previous release: `cachyos-7.4.0-2`

### Changes since `cachyos-7.4.0-2`

- Updated branch: **7.4/amd-pstate**
    - `+` cpufreq: amd-pstate: Finalize prefcore before registration
    - `+` cpufreq: amd-pstate: Set asymmetric CPU capacity on hybrid platforms
    - `+` platform/x86/amd: hfi: Stand down when amd-pstate CAS is active
- Updated branch: **7.4/cachy**
    - `+` Revert "sched/fair: do not push running tasks to better cores from newidle"
    - `+` sched/fair: Avoid priority-only newidle pushes within the LLC
- Updated branch: **7.4/fixes**
    - `+` ACPI: PNP: Leave MSFT0101 TPMs to platform drivers
    - `+` kbuild: build rust crates in parallel with the rest of the build
    - `+` kbuild: implement and use depcheck to check dependency timestamps
    - `+` kbuild: update build speedup series to v8
    - `+` nvme-pci: add NVME_QUIRK_DMAPOOL_ALIGN_512 for Kingston NV3
    - `+` r8169: flush the ISR clear before scheduling NAPI on MSI-X
    - `+` rust: make exports.o depend on the headers generated for it
    - `+` wifi: mt76: mt7925: let the firmware handle TX block ack
    - `+` wifi: mt76: mt7925: reorder RX frames for firmware block ack sessions
    - `+` x86/cpu: Work around missing prefetch on old clangs
- Updated branch: **7.4/mglru-fg**
    - `+` mm/damon: convert to LRU refs based operations for MGLRU
    - `+` mm: factor out folio_mark_accessed_vma()
    - `+` mm/huge_memory: mark folio as accessed more accurately on split
    - `+` mm/khugepaged: convert to LRU refs based operations for MGLRU
    - `+` mm/madvise: adapt for LRU refs based operations for MGLRU
    - `+` mm/memcg: add folio-based lruvec live helper
    - `+` mm: memcg: always move nr_pages on reparenting for all zones
    - `+` mm/memcontrol: allow update of LRU statistic without holding LRU lock
    - `+` mm/memcontrol: avoid potential counter leak when reparenting local stats
    - `+` mm/mglru: deactivate anon folios into the oldest generation
    - `+` mm/mglru: folio LRU refs based active/inactive number accounting
    - `+` mm/mglru: frequency guided workingset promotion (MGLRU-FG)
    - `+` mm/mglru, gup: mark folios referenced via a fast helper
    - `+` mm/mglru: make folio_inc_lru_refs lruvec lockless
    - `+` mm/mglru: make folio lru referenced times count a generic API
    - `+` mm/mglru: make generation page counters atomic
    - `+` mm/mglru: make PG_workingset helpers work based on folio LRU refs
    - `+` mm/mglru: move add/del LRU size accounting out of lru_gen_update_size()
    - `+` mm/mglru: pass a seq range to lru_gen_add_folio()
    - `+` mm/mglru: rename the generation offset in lru_gen_folio_seq()
    - `+` mm/mglru: skip the flags cmpxchg when nothing changes
    - `+` mm/mglru, smaps: convert to LRU refs based operations for MGLRU

### Applied branches

#### 7.4/cachy
- `ea764a1506a6` Revert "sched/fair: do not push running tasks to better cores from newidle"
- `17c4e7084a74` sched/fair: Avoid priority-only newidle pushes within the LLC

#### 7.4/fixes
- `2e2558811302` wifi: mt76: mt7925: let the firmware handle TX block ack
- `3405b689caba` wifi: mt76: mt7925: reorder RX frames for firmware block ack sessions
- `a62ffcc865d9` kbuild: implement and use depcheck to check dependency timestamps
- `d3662bacd033` rust: make exports.o depend on the headers generated for it
- `f33dd0e969ed` kbuild: build rust crates in parallel with the rest of the build
- `3d0412e96183` kbuild: update build speedup series to v8
- `8fa21eeee283` x86/cpu: Work around missing prefetch on old clangs
- `7a358c74f08f` ACPI: PNP: Leave MSFT0101 TPMs to platform drivers
- `965f29e824b9` nvme-pci: add NVME_QUIRK_DMAPOOL_ALIGN_512 for Kingston NV3
- `9fb0c380e0b6` r8169: flush the ISR clear before scheduling NAPI on MSI-X

#### 7.4/mglru-fg
- `a6b3ff8d6567` mm/memcontrol: allow update of LRU statistic without holding LRU lock
- `7ed828d8f01b` mm/memcontrol: avoid potential counter leak when reparenting local stats
- `abd19fe80296` mm/memcg: add folio-based lruvec live helper
- `6ca3a685a904` mm/mglru: rename the generation offset in lru_gen_folio_seq()
- `072f05fa9bef` mm/mglru: make generation page counters atomic
- `9ce1bebd0828` mm/mglru: skip the flags cmpxchg when nothing changes
- `98f68ecdd089` mm/mglru: frequency guided workingset promotion (MGLRU-FG)
- `e224f5128fb3` mm/mglru: make folio lru referenced times count a generic API
- `22a7b196b16a` mm/mglru: move add/del LRU size accounting out of lru_gen_update_size()
- `066e0430e244` mm/mglru, gup: mark folios referenced via a fast helper
- `d42b50a8bb78` mm/mglru, smaps: convert to LRU refs based operations for MGLRU
- `8b58da7152bf` mm/damon: convert to LRU refs based operations for MGLRU
- `486a4c3a7871` mm/khugepaged: convert to LRU refs based operations for MGLRU
- `709968d60eec` mm/madvise: adapt for LRU refs based operations for MGLRU
- `a8abe52ba588` mm: factor out folio_mark_accessed_vma()
- `54ceb4b534d2` mm/huge_memory: mark folio as accessed more accurately on split
- `20c2e8df9774` mm/mglru: make PG_workingset helpers work based on folio LRU refs
- `780f3f724885` mm/mglru: folio LRU refs based active/inactive number accounting
- `09e7e1f20525` mm/mglru: make folio_inc_lru_refs lruvec lockless
- `177900d2eb54` mm: memcg: always move nr_pages on reparenting for all zones
- `700e460c46c0` mm/mglru: pass a seq range to lru_gen_add_folio()
- `b4cab1674154` mm/mglru: deactivate anon folios into the oldest generation

#### 7.4/amd-pstate
- `994181fb484f` cpufreq: amd-pstate: Finalize prefcore before registration
- `77bed69820ae` cpufreq: amd-pstate: Set asymmetric CPU capacity on hybrid platforms
- `3138418ac144` platform/x86/amd: hfi: Stand down when amd-pstate CAS is active

#### 7.4/cachy
- `2f15a250eb80` sched/fair: do not push running tasks to better cores from newidle

#### 7.4/sched
- `1d86ef97cc0a` sched/cache: Reduce the overhead of task_cache_work by only scan the visisted cpus
- `2d64c33370f8` softirq: Treat an interrupted idle task as idle in tick_irq_exit()
- `c1a6b52614e1` sched/fair: Exclude delayed-dequeued tasks from sum_nr_running
- `16366092474f` sched/fair: Use runnable task imbalance for asymmetric groups
- `f8424da1d172` sched/numa: Ignore stale task placement state
- `253c08492b41` sched/numa: Don't migrate memory on stale placement state
- `23784b384be8` sched/numa: Only pick a fair task as a swap partner
- `2b611113eba5` locking/rwsem: Don't let readers retain the lock past a queued writer

#### 7.4/zswap
- `bae6af98ce57` mm: zswap: use separate compression and decompression requests
- `07eb94ba8c9e` crypto: acomp - enforce MAX_SYNC_COMP_REQSIZE
- `e8304eb5980f` mm: zswap: use stack requests for synchronous decompression
- `077256d7f30c` mm/zswap: batch the writeback IO of consecutive entries
- `101f51e8d16a` mm/zswap: plug the writeback IO of an LRU walk
- `266fe0ad68d1` mm: bypass swap readahead for zswap
- `5151bc644627` mm/shmem: bypass swap readahead for zswap
- `8c5bf293d521` mm/zswap: drop the stale zswap entry of a zero folio
- `425d58b52a10` mm/zswap: validate dlen and normalize comp_ret on compression success
- `be747de8761e` zswap: do not free the entry if its pool is NULL

#### 7.4/zram
- `617b472b315e` zram: prefix backends printk-s
- `d6e6dc67268c` zram: remove debugfs entry on init failure
- `1a9a1c3af30d` zram: reset writeback state in zram_reset_device()
- `7b9eef800940` zram: move mark_slot_accessed() under existing slot lock sections
- `7bf5ed4513f9` zram: remove stale WARN_ON() from zram_read_page()
- `0d4df8ba512e` zram: zstd: do not allocate empty C/D-dictionaries
- `21b0b9b299ea` zram: lz4hc: pre-initialize dictionary stream in setup_params
- `080baf4097fc` zram: lz4: use LZ4_decompress_safe_usingDict()
- `0c718928b646` zram: lz4hc: use LZ4_decompress_safe_usingDict()
- `1d6f9adafd04` zram: zstd: do not use kvzalloc() for zstd allocations
- `e2f9eba1f037` zram: split zcomp into separate R/W streams
- `0187bd1f530d` zram: introduce shared decompression streams
- `f7a0cdd67351` zram: allocate bounce buffer for spanning objects
- `fce02b4c9978` zram: borrow idle decompression streams in exclusive mode
- `9006b04bb4b0` zram: use a singleton compression context for recompression
- `5e8e0159573c` zram: fix quadratic writeback bitmap search
- `0fb9866775a9` zram: lz4/lz4hc: accept dictionaries of more than 64 KiB

#### 7.4/vesa-dsc-bpp
- `71c6d5866488` drm/edid: rename VESA block parsing functions to more generic name
- `eeb526cf53f1` drm/edid: prepare for VESA vendor-specific data block extension
- `aae51aa5f092` drm/edid: MSO should only be used for non-eDP displays
- `ce5310bd8a3c` drm/edid: parse DSC DPP passthru support flag for mode VII timings
- `f0c17d781cce` drm/edid: for consistency, use mask everywhere for block rev parsing
- `68cb559b5897` drm/edid: parse DRM VESA dsc bpp target
- `0e1bbe633afc` drm/amd: use fixed dsc bits-per-pixel from edid
- `32959ecc3c01` drm/amdgpu: dsc: Fix max_qp limits to match VESA DSC 1.1 spec

#### 7.4/t2
- `62eb27167abf` Add t2bce driver stack
- `38de8bc10a46` Integrate t2bce driver stack
- `1544c6792a98` i915: 4 lane quirk for mbp15,1
- `3658a4208821` apple-gmux: allow switching to igpu at probe
- `edd950351dda` treewide: add backend for macsmc
- `92c40cf31305` platform/x86: add backend for macsmc in intel macs using ACPI
- `eb50b42fa7b5` watchdog: add driver for apple smc
- `3317bfa30900` iio/light: add new driver for macsmc
- `94b5ad58677f` iio/accel: add driver for apple SMS
- `fe784d8630aa` leds: add support for macsmc kbl
- `d6bbc6f9864c` rtc: add support for x86 macs in macsmc-rtc
- `370527dd4f2d` treewide: Add a flag to detect the Apple T2 chip
- `e38526508d65` treewide: disable other rtc's in t2 macs
- `6c1ef2ce5f4a` power/supply: add support for x86 macs in macsmc-power
- `4bc1b2934172` acpi: disable battery and adapter for x86 apple machines
- `4628c83d7519` hwmon/macsmc: add more types
- `bb55c2d10799` hwmon: add support for x86 macs in macsmc-hwmon
- `9b4ed63c0a5c` HID: add device IDs for Apple SPI HID devices
- `b5029ae5edfe` HID: add HOST vendor/device IDs for Apple MTP devices
- `7a4907a3e6cc` HID: core: Handle HOST bus type when announcing devices
- `333c0d55ea75` HID: Bump maximum report size to 16384
- `674c17db8af7` HID: apple: Bind Apple silicon SPI devices
- `002acac5c9c9` HID: apple: Bind to HOST devices for MTP
- `a4dde0da3cee` DO NOT MERGE: HID: apple: Add fnmode which ignores function keys
- `fe975b0549a1` HID: magicmouse: use a define of the max number of touch contacts
- `2f99fe9297f9` HID: magicmouse: use struct input_mt_pos for X/Y
- `bf971bf9fa16` HID: magicmouse: use ops function pointers for input functionality
- `412414697121` HID: magicmouse: add support for Macbook trackpads
- `9e72105d05f7` fixup! HID: magicmouse: add support for Macbook trackpads
- `de789f7e91c7` HID: magicmouse: Add MTP multi-touch device support
- `b0745da55397` HID: magicmouse: Add .reset_resume for SPI trackpads
- `802aadc3f85d` HID: magicmouse: Handle touch controller resets on SPI devices
- `0e866c4c6282` HID: magicmouse: Query device dimensions via HID report
- `56e8b4516703` WIP: HID: transport: spi: add Apple SPI transport
- `46e2c4b65fac` soc: apple: Add DockChannel driver
- `cd69c18c7067` HID: Add Apple DockChannel HID transport driver
- `d973720bcde0` soc: apple: Add RTKit helper driver
- `80493c3af31c` HID: magicmouse: Add support for trackpads found on T2 Macs
- `6d3ea71a49b0` drm/amd/pm: Fix boot problems in 5300
- `b88960337f46` drm/i915/fbdev: Discard BIOS framebuffers with mismatched dimensions
- `58f6309c220d` amdgpu: add support for 5K
- `9e6c2432c668` ACPI: x86: Apple T2 systems need early CPU offlining
- `7fa9ebcef119` Bluetooth: hci_event: strip Broadcom vendor bits from legacy adv report type
- `1e99d70ab2cb` fix
- `74567995f4e1` platform/x86: macsmc-acpi: fall back to polling on missed interrupt
- `7159408f8a67` mfd/macsmc: add ioctl to access smc keys
- `105626e93629` hwmon: macsmc: use descriptive names for power zone sensors
- `b8ba08a5805f` vga_switcheroo: Defer probe of display devices on T2 Macs
- `0d8c06e806f9` platform/x86: macsmc: restrict the ACPI SMC stack to T2 Macs

#### 7.4/snd-codecs
- `00b0b450dd81` Sound support for the Samsung Galaxy Book 4
- `35d9b7885bb9` Rename model number of Book4 360 and Book4 Pro
- `d25c9ae14f5e` Added fixup model
- `55e4eefa12d2` Typo: Book 4 360 was a Book 4 Pro 360
- `530dc9e30c7c` Added Galaxy Book 5 and removed duplicated line
- `9e003a8b8bf6` Added support for Book4 Pro 16-inch and Book4 Ultra
- `3f666c1ae4d5` Put the new biquads from the official Samsung firmware in the firmware blob
- `620ad87d81ec` hda/max98390: Remove unused variables

#### 7.4/mglru-fg
- `d19d68bdef88` mm/memcontrol: allow update of LRU statistic without holding LRU lock
- `71970bd5b27b` mm/memcontrol: avoid potential counter leak when reparenting local stats
- `e661dd4235b8` mm/memcg: add folio-based lruvec live helper
- `36f5ee67007b` mm/mglru: rename the generation offset in lru_gen_folio_seq()
- `b6953126aed9` mm/mglru: make generation page counters atomic
- `abc7ba1b7295` mm/mglru: skip the flags cmpxchg when nothing changes
- `c39167b7343b` mm/mglru: frequency guided workingset promotion (MGLRU-FG)
- `a85ed50e535c` mm/mglru: make folio lru referenced times count a generic API
- `9205470898e1` mm/mglru: move add/del LRU size accounting out of lru_gen_update_size()
- `20381eec2f99` mm/mglru, gup: mark folios referenced via a fast helper
- `d2f24792bbfb` mm/mglru, smaps: convert to LRU refs based operations for MGLRU
- `92cbcff7cd27` mm/damon: convert to LRU refs based operations for MGLRU
- `97fc9b1c1cc4` mm/khugepaged: convert to LRU refs based operations for MGLRU
- `f5b9a3623fad` mm/madvise: adapt for LRU refs based operations for MGLRU
- `facf28bbf3ae` mm: factor out folio_mark_accessed_vma()
- `591ecef48437` mm/huge_memory: mark folio as accessed more accurately on split
- `473abeca99f6` mm/mglru: make PG_workingset helpers work based on folio LRU refs
- `9888a0a1a707` mm/mglru: folio LRU refs based active/inactive number accounting
- `227f8ca57ddb` mm/mglru: make folio_inc_lru_refs lruvec lockless

#### 7.4/fixes
- `efc5ee89f3a9` x86/cpu/amd: Don't clear RDSEED32 bit on znver5
- `8f2420566682` drm/i915/rc6: Disable RC6 for InfinityBook Pro Gen8
- `6565c3935aeb` drm/i915/rc6: Add another Boardname to "Disable RC6 for InfinityBook Pro Gen8"
- `483be23f5a7f` Add BT support for PRIME B650M-A AX6 II motherboard
- `7e1deb8b45d9` bluetooth: btusb: Add VID/PID 13d3:3625
- `1b619e625f9e` sched/fair: do not scan twice in detach_tasks()
- `3be2451b9cec` sched/core: Make finish_task_switch() and its subfunctions always inline
- `1b0f47ed1cb7` USB: core: sanitize string descriptors against C0 control characters
- `235ada63c173` wifi: iwlwifi: mld: skip TX when firmware is dead
- `b78933fd2bb9` sof: Add quirk for Dell XPS 13 DX13260
- `303a243dbd6e` Revert "drm/gud: validate TV mode names before creating enum property"
- `d0eb747788d7` HID: logitech-hidpp: read G920 force feedback config before hid_connect()
- `83872cdd2342` HID: playstation: Ignore DualSense Bluetooth audio reports as input
- `2e5944efab16` drm/amd/pm: Fix SMU messages after system resume for smu 11.0.x
- `75980910e90c` media: i2c: max96717: fix field_prep() value overflow in pin config
- `737204a89c61` kbuild: calculate list, composite object state per object
- `29cf1dfea6a7` modpost: cache section relocation mismatch state
- `64db0d233f66` modpost: emit module descriptors as assembly
- `4313fcc77d3d` kbuild: batch module finalisation
- `9f2da1d1eca9` xarray: initialise the offset of a new root node
- `aad60a67df26` Revert "drm/amd/pm: Fix SMU messages after system resume for smu 11.0.x"
- `550fe789f750` Bluetooth: hci_conn: Introduce HCI_QUIRK_BROKEN_HCI_TRANSPORT_UNIT_SIZE
- `24a2744431c5` Bluetooth: btusb: Fix broken HFP over HCI data path for Intel controllers
- `bf7257b9d4a8` Bluetooth: btusb: Fix broken HFP over HCI data path for Intel 8087:0a2a
- `aec311340138` wifi: rtw89: correct reported RX freq to prevent dropping by mac80211
- `7a623259501a` mm/mglru: skip lru_gen_age_node() during boosted reclaim
- `38bc3863359f` mm/mglru: cap priority in lruvec_is_reclaimable()

#### 7.4/cachy
- `231c8ea46ddc` add sysctl to allow disabling unprivileged CLONE_NEWUSER
- `6eb097466db8` Kconfig: Add CONFIG_CACHY
- `3d44180e5aec` Kconfig.hz: Add additional timer frequency options
- `c1e6b6704b03` mm: Increase VM_READAHEAD_PAGES to 256K
- `d37872becb8a` CACHY: mm/vmscan: Increase vm_swappiness to 100
- `afb3309cd992` CACHY: sched/fair: Tweak EEVDF for interactivity
- `9013b6732fb7` Kconfig: Restore CONFIG_OPTIMIZE_FOR_PERFORMANCE_O3
- `2f995c8ff77f` kbuild: Add GCC SMS-based modulo scheduling
- `31ec9249a53e` drivers/pci: Add ACS override support
- `904622c78578` Input: evdev - use call_rcu when detaching client
- `77758a5f968f` CACHY: Enable background reclaim of hugepages
- `e059b8013a18` CACHY: Disable watermark boosting by default
- `e788b48e8add` CACHY: Disable proactive compaction by default
- `e6be7131d072` drm/amd: Move AMD_PRIVATE_COLOR to Kconfig
- `784473310827` CACHY: v4l2-core: add v4l2loopback
- `5836dd69edd5` intel-pstate: Implement "enable" parameter
- `f1789f237067` scsi: Add VHBA driver
- `60d7f0c0fc1d` Kconfig.preempt: Remove CONFIG_EXPERT dependency from PREEMPT_RT
- `940d2c424458` arch/x86: Add x86_64 ISA and Zen4 compiler optimizations
- `7c8bbc573b06` CACHY: Disable split lock mitigation by default
- `addd3df5015a` linux7.1-rc1-ADIOS-3.2.0
- `234d8d29a654` CACHY: Use BFQ for SQ devices and mq-deadline for MQ devices
- `cad701e761ad` ACPI: processor: Disable bus master check for AMD
- `29e4cc9f8148` tag-release: Add script to easier create a release and tag
- `74861a60eed0` tag-release: Update script to include commits from branches
- `082cc1461c67` tag-release: Move tarball to pkgbuilds dir for naim
- `61cdf75e596b` CACHY: mm: lru-gen: Protect the working set of the last 100 jiffies
- `67a327d78ed4` kbuild: add resolve_btfids to pacman PKGBUILD
- `4ebe06ef2943` tag-release: Update script
- `57de144cd2ee` Kbuild: Enable LLVM machine pipeliner
- `caddf4c67923` tag-release: Update script
- `ed7941f022f6` readdir: add unlikely hint on len check
- `c68596b3d5f0` sched/core: add some branch hints based on gcov analysis
- `2a9e341aea4f` tag-release.sh: GPG-sign release tarballs before upload
- `7bbef43724f4` tag-release: Update to include .0
- `7d08a1d2c28c` list: Mark some functions as __always_inline
- `34e71d21bab6` 7.2-rc1-poc-selector-v2.6.3
- `cc0aea4d480a` mm/swap_state: Disable swap-in readahead
- `558e6ecb0a51` x86: implement tsc=directsync for systems without IA32_TSC_ADJUST
- `1eaed841f055` x86: touch clocksource watchdog after syncing TSCs
- `4a54b10c116e` x86: save/restore TSC counter value during sleep/wake
- `4f047e59bf90` x86: only restore TSC if we have IA32_TSC_ADJUST or directsync enabled
- `b2fe07cd61da` x86: don't check for random warps if using direct sync
- `aa35f6d8970e` x86: revert extra time added to check for tsc wraps
- `f2092b178b9d` iosched-7.3: update ADIOS to 3.3.0
- `d90db2e16b8a` fixup! iosched-7.3: update ADIOS to 3.3.0
- `b95e69f54e20` PCI: Add Intel remapped NVMe device support
- `5da86c6ef02e` rust: Allow BTF generation with Rust + LTO
- `3ead88d45139` fixup! drivers/pci: Add ACS override support
- `9445cf59729f` Revert "7.2-rc1-poc-selector-v2.6.3"
- `7b7d7527347b` CACHY: Change default cgroup_mode to max
- `9f23ee1374c4` CACHY: Disable DELAY_DEQUEUE
- `0bdb938f2104` NAP Governor 0.6.6
- `21cc3bcb089c` CACHYMOD: sched/fair: Restrict NI_RANDOM throttling to !SD_SHARE_LLC domains
- `3150e902a225` CACHY: drop unused modulo scheduling
- `f329d4227f02` kbuild: revert resolve_btfids from PKGBUILD
- `d7acc9e6c2d6` CACHYMOD: sched/fair: Reduce newidle_ratio sample window to 512 (16/512 floor)
- `ba0eb73f2b20` cpuidle: nap: Make the governor opt-in
- `f2b79b8927ab` sched/fair: Avoid redundant updates for unchanged default slices
- `04a86bef5657` block: return early when the elevator doesn't change
- `ef9bd8171191` ftrace: Speed up module enable by binary searching module symbols
- `4720e4756b72` cpuidle: nap: Update the governor to 0.7.1
- `a10d2ed281fe` Revert "CACHY: Disable DELAY_DEQUEUE"

#### 7.4/bbr3
- `0bb7e33c343e` tcp/bbr3: add BBRv3 congestion control
- `52d4c20f2804` bbr: Fix bbr name to bbr3

#### 7.4/amd-pstate
- `d214378ca1fc` cpufreq: amd-pstate: Set asymmetric CPU capacity on hybrid platforms
- `9e8d396e93db` platform/x86/amd: hfi: Stand down when amd-pstate CAS is active

