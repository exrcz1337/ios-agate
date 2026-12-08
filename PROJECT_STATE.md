# HACKIOS-AGATE: XNU & iOS 16.5 Bring-Up for Xiaomi 11T (MediaTek MT6893)

> **Document Version**: 2.0 (Comprehensive Handover for AI / Engineer)  
> **Last Updated**: 2026-10-24  
> **Target Device**: Xiaomi 11T (`agate` / `k11t`, MediaTek Dimensity 1200 / `MT6893`)  
> **Target System**: Darwin 22 / iOS 16.5 (XNU kernel ARM64)  
> **Lead Developer**: `exerczz1`

---

## 1. USER RULES & CORE CONSTRAINTS (MUST STRICTLY FOLLOW)

When developing or modifying code for this project, you **MUST** follow these rules without exception:
1. **Developer Nickname**: `exerczz1` (use wherever git author/committer is needed).
2. **Git Commits**: ALWAYS commit with flags `-s -S` (`git commit -s -S -m "..."`). All commits must be GPG signed and signed-off.
3. **NO COMMENTS IN CODE**: Do **NOT** leave comments (`//`, `/* */`, `#`) in any code changes. The code must be completely clean and self-explanatory.
4. **Environment**: Primary development environment is **WSL2 (Ubuntu)**.
5. **Keep It Simple**: Keep solutions minimal, clean, and direct. Avoid unnecessary abstraction layers, wrappers, or overcomplications.
6. **Strict Task Adherence**: Do **not** do things the user did not explicitly request.
7. **Verification**: Double-check your work (disassembly, file sizes, git status, builds) before reporting back.

---

## 2. PROJECT REPOSITORIES & PATHS

### Workspace Locations
| Path | Environment | Description |
|---|---|---|
| `c:\Users\exerczz1\Documents\ios-agate` | Windows | Root workspace containing project docs, scripts, and output images |
| `/home/exerczz1/ios-agate/shim` | WSL2 | Baremetal boot shim repo (branch `main`) |
| `/home/exerczz1/hackios/hackios-xnu-kernel` | WSL2 | XNU kernel & payload bundler (branch `hackios`) |
| `/home/exerczz1/hackios/hackios-xnu-kernel/userland` | WSL2 | Userland tools, launchdaemons, scripts, `build.sh` |
| `/home/exerczz1/hackios/hackios-xnu-kernel/ios165` | WSL2 | iOS 16.5 extraction tools (`fetch.sh`, `fetch-from-ipsw.py`) |

### Output Image Locations
- **Shim boot image (WSL)**: `/home/exerczz1/ios-agate/shim/out/shim-boot.img`
- **Shim boot image (Windows)**: `C:\Users\exerczz1\Documents\ios-agate\shim\out\shim-boot.img`
- Size: Exactly 134,217,728 bytes (128 MB) with Android Boot Image Header v2 and AVB hash footer.

---

## 3. HARDWARE & ARCHITECTURE OVERVIEW

- **SoC**: MediaTek Dimensity 1200 (`MT6893`)
  - 1x Cortex-A78 @ 3.0 GHz (Core 0)
  - 3x Cortex-A78 @ 2.6 GHz (Cores 1..3)
  - 4x Cortex-A55 @ 2.0 GHz (Cores 4..7)
- **Interrupt Controller**: ARM GICv3
  - GICD: `0x0c000000` (256 KB)
  - GICR: `0x0c040000` (2 MB)
- **Display Subsystem**:
  - Panel: Novatek `NT37701` AMOLED, 1080x2400 @ 120 Hz
  - Mode: Command Mode DSI with hardware dual-slice Display Stream Compression (DSC)
  - Physical Framebuffer: DRAM at `0x7E020000`, 24-bit RGB888 (3 bytes/pixel), stride 3240 bytes (1080 * 3)
  - DMA Layer: MediaTek OVL0 Layer 0 reading physical DRAM
- **Storage**: UFS 3.1
- **Boot Flow**:
  1. Primary Bootloader (MediaTek LK / ABL) runs from `boot` partition
  2. Shim (`shim/start.S` -> `shim/loader.c`) executes in EL1
  3. Shim boots Core 1 via PSCI `CPU_ON` (`0xc4000003`, target MPIDR `0x100`) to run `dsi_flush_loop` (DSI DCS commands `0x2c` / `0x3c`)
  4. Shim unpacks payload (`test-payload.bin`), sets up Device Tree (`chosen/memory-map/RAMDisk`), jumps to XNU kernel with `x0 = &loader_return_stub`.

---

## 4. CURRENT BOOT PROGRESSION & STATUS

### Completed Milestones (100% Working)
1. **Baremetal Display & AMOLED Flusher**:
   - Flushes framebuffer from Core 1 or on `loader_return` / `panic`.
   - Text console with glyph rendering, scrolling, and panic dumping.
2. **Mach Kernel Bootstrap**:
   - Processor topology, threads, memory zones, compressor, ML locks.
   - SError unmasking bypass (`bc64d15`): kept SError masked during interrupt enable and idle init to prevent platform SError crash.
   - MMU lockdown & bootstack replacement (`_machine_lockdown`).
3. **BSD Subsystems Bootstrap**:
   - `proc0`, `kauth_init`, `mcache`, `bsd_bufferinit`, `vfsinit`.
   - Networking: `mbinit`, `socketinit`, `skywalk`, `dlil`, pseudo-devices `kminit`, `loopattach`, `net_init_run`.
   - `IOKitBSDInit`, `inittodr`, `setconf`.
4. **Root Device Discovery (`_IOFindBSDRoot`)**:
   - Stock XNU calls `waitForMatchingService` and `IOSleep(5000)` waiting for storage drivers. Because GIC timer interrupts are not hooked into the `bcm2837` target XNU build, any deadline sleep hangs forever.
   - **Fix Applied**: Bypassed the sleep loop in `_IOFindBSDRoot` (`0xa2b580: b 0xfffffff007a2f68c`), while preserving `dev_t *root` onto the stack (`str x19, [sp, #0x18]`) to avoid Kernel Data Abort (`0x7ad6f70`).
5. **RAM-Disk Registration (`mdevadd`)**:
   - Kernel parses `/chosen/memory-map/RAMDisk` node from Device Tree.
   - Calls `_mdevadd` which creates block device `/dev/md0` (`major 6, minor 0`, `0x06000000`) and raw character device `/dev/rmd0`.
   - Confirmed on real hardware:
     `Added memory device md0/rmd0 (01000000/0D000000) at FFFFFFF0082E4000 for 0000000000008000`.
6. **First Userland Pipeline (`hello` via `mockfs`)**:
   - `prebuilt/userland/hello`: Raw static ARM64 Mach-O binary.
   - When payload ramdisk contains a standalone Mach-O executable without APFS, `mockfs` mounts `/dev/md0` directly and presents it as `/sbin/launchd`.
   - Process 1 (PID 1) executes, writes to `/dev/console`:
     ```text
     Hello from user space on Darwin!
     I am process 1, uid 0, console fd 3.
     ```
   - Calls `exit(0)`, triggering expected `panic: init died`, which flushes console to screen.

---

## 5. REPOSITORY COMMIT CHRONOLOGY

### Commits in `hackios-xnu-kernel`
- `aad6857` (Latest): `xnu: preserve root dev pointer on stack in IOFindBSDRoot` (Fixes Kernel Data Abort at `0x7ad6f70`)
- `b7c7cf0`: `xnu: bypass waitForMatchingService in IOFindBSDRoot for ramdisk boot`
- `d9ff966`: `xnu: restore IOFindBSDRoot and prepare for hello ramdisk boot`
- `756e8f1`: `xnu: stub IOFindBSDRoot to avoid indefinite sleep`
- `e601a5f`: `xnu: restore IOFindBSDRoot call with return on mount failure`
- `dd2334d`: `xnu: advance loader return hook to IOFindBSDRoot`
- `9313079`: `xnu: advance loader return hook to IOKitBSDInit`
- `7946bc3`: `xnu: move loader return hook right before mbinit in bsd_init`
- `f9325a4`: `xnu: hook root mount failure to return to loader`
- `4c13ca4`: `xnu: advance loader return hook to bsd_init after banner`
- `428e69b`: `xnu: return to loader right after ml_set_interrupts_enabled`
- `bc64d15`: `xnu: keep SError masked during interrupt enable and idle init`
- `6cb008c`: `xnu: dump serror registers on panic`
- `5097e76`: `xnu: omit secure-only GICR_IGRPMODR0 write`
- `9d85bfd`: `xnuloader: remove invalid runtime virtual patches`

### Commits in `ios-agate/shim`
- `956b3b3` (Latest): `shim: synchronize DSI flush loop with DSI busy status`
- `2ae1235`: `shim: restore secondary core DSI flusher`
- `2686a1f`: `shim: revert secondary core DSI flusher to fix DSC panel desync`
- `04c7f2e`: `shim: start dsi_flush_loop on cpu 1 for live amoled framebuffer scanout`
- `728ac0b`: `shim: handle serror exception and flush pending serror before loader`

---

## 6. BUILD & FLASHING INSTRUCTIONS

All builds must be run inside **WSL2** (`Ubuntu`).

### 1. Build Payload (`test-payload.bin`)
To package XNU kernel with `hello` ramdisk:
```bash
cd /home/exerczz1/hackios/hackios-xnu-kernel
python3 xnuloader/mkpayload.py \
    -o out/test-payload.bin \
    kernel=prebuilt/mach.development.bcm2837 \
    ramdisk=prebuilt/userland/hello \
    --cmdline='-v rd=md0'
```

### 2. Build Shim and Boot Image
```bash
cd /home/exerczz1/ios-agate/shim
./build.sh
cp out/shim-boot.img /mnt/c/Users/exerczz1/Documents/ios-agate/shim/out/shim-boot.img
```
*Note: `build.sh` automatically compiles the C & ASM files, links `shim.elf`, strips binary, embeds `out/test-payload.bin` as ramdisk, appends DTB, packages with `mkbootimg`, signs with `avbtool` using test key RSA2048, and verifies with host test.*

### 3. Flash to Device (from Windows or WSL)
In Windows Command Prompt or PowerShell:
```cmd
fastboot flash boot C:\Users\exerczz1\Documents\ios-agate\shim\out\shim-boot.img
fastboot reboot
```

---

## 7. NEXT STEPS FOR FULL iOS 16.5 USERLAND

Once the `hello` mockfs boot is confirmed on device:

### Step 1: Download & Extract iOS 16.5 IPSW Files
Run the fetch script in WSL:
```bash
cd /home/exerczz1/hackios/hackios-xnu-kernel/ios165
./fetch.sh
```
- Downloads ~7.4 GB from Apple CDN (Rootfs APFS DMG, Cryptex DMG, ARM64 dyld shared cache for `iPhone10,3_6` / iPhone X).
- Unpacks using 7z (APFS support) and `unzbm` (LZBITMAP decompression).

### Step 2: Build APFS Images
Run the userland builder:
```bash
cd /home/exerczz1/hackios/hackios-xnu-kernel/userland
./build.sh
```
Outputs:
- `root.apfs`: ~4 MB APFS container holding `/redwood` init, LaunchDaemons, test utilities.
- `system.apfs`: ~2.5 GB APFS container holding the real iOS 16.5 rootfs, dyld shared cache, `/sbin/launchd.ios`, backboardd, SpringBoard.

### Step 3: Boot Full iOS
- For RAM boot: package `root.apfs` and `system.apfs` into the loader resident RAM area.
- For Flash boot: partition phone UFS storage and flash `system.apfs` to a dedicated partition.
