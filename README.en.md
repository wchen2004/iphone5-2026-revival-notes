# Reviving a 14-Year-Old Carrier-Locked iPhone 5 in 2026 (Windows-Only Field Notes)

[繁體中文](README.md) | **English**

> Technical field notes on reviving a 2013 Sprint carrier-locked 16GB **iPhone 5 (`iPhone5,2`)** in **2026**, using **Windows only** (no macOS or Linux).
> Covers **iOS 10.3.4 carrier-lock hacktivation & permanent untethered jailbreak**, **DFU-free cross-partition CoolBooter iOS 6.1.4 hacktivation**, **2026 App Store revival**, **rootfs space recovery**, and **hardware/NAND panic forensics**.

---

## Open-Source Credits & Shout-outs

Bringing a 14-year-old iPhone back to life in 2026 is only possible thanks to the legacy iOS jailbreak and preservation community. Huge credit to the original maintainers and developers:

| Project / Developer | License / Source | Role in This Build |
| :--- | :--- | :--- |
| **[overcast302/hacktiv8](https://github.com/overcast302/hacktiv8)** | MIT | Handled the initial **iOS 10.3.4 carrier-lock bypass**, and provided the core `lockdownd` binary patch logic used for our cross-partition iOS 6 dual-boot unlock |
| **[staturnzz/procyon](https://github.com/staturnzz/procyon)** | MIT | Permanent 32-bit iOS 10.0–10.3.4 untethered jailbreak |
| **[LukeZGD](https://github.com/LukeZGD)** | Open Source | Long-time maintainer of 32-bit jailbreak tooling, Cydia repositories, and the legacy iOS ecosystem |
| **[CoolBooter](https://coolbooter.com/)** | Freeware | Enables dual-booting classic iOS 6 alongside iOS 10 on 32-bit devices |
| **[kok3shiX (dora2ios)](https://dora2ios.web.app/)** | Freeware | Initial semi-untethered jailbreak bootstrap on iOS 10.3.4 |
| **Pod** / **Computershik73** / **InvoxiPlayGames** | Cydia Repos | Maintainers of key tweaks keeping legacy iOS authentication and App Store compatibility alive in 2026 |
| **Antigravity (AI Collaboration)** | — | Assisted throughout with source code review, binary inspection, cross-partition workflow verification, and kernel panic log analysis |

> [!NOTE]
> **Scope & Legal Disclaimer**
> - This repository contains **plain-text technical documentation and field notes only**. No copyrighted Apple firmware (IPSW) or third-party IPA files are hosted or distributed here.
> - "Unlocking" in these notes refers **strictly to carrier SIM lock bypass (hacktivation) on legacy 32-bit devices**. This project **does not cover or provide** any Apple ID / iCloud Activation Lock bypass.

---

## Table of Contents
1. [Device Setup & Final Results](#1-device-setup--final-results)
2. [Stage 1: iOS 10.3.4 Carrier-Lock Bypass & Permanent Untether](#2-stage-1-ios-1034-carrier-lock-bypass--permanent-untether)
3. [Stage 2: CoolBooter iOS 6.1.4 Dual-Boot & DFU-Free Cross-Partition Unlock](#3-stage-2-coolbooter-ios-614-dual-boot--dfu-free-cross-partition-unlock)
4. [Stage 3: Restoring iOS 10 App Store & Apple Music Radio in 2026](#4-stage-3-restoring-ios-10-app-store--apple-music-radio-in-2026)
5. [Stage 4: Rescuing the 16GB Rootfs & System Cleanup](#5-stage-4-rescuing-the-16gb-rootfs--system-cleanup)
6. [Stage 5: Classic iOS 6.1.4 Setup & 3D Cover Flow](#6-stage-5-classic-ios-614-setup--3d-cover-flow)
7. [Appendix: Hardware Inspection & Random Black-Screen DFU Forensics](#7-appendix-hardware-inspection--random-black-screen-dfu-forensics)

---

## 1. Device Setup & Final Results

| Item | Details |
| :--- | :--- |
| **Test Device** | iPhone 5 (`iPhone5,2`, A1429 Sprint 16GB White, carrier SIM-locked) |
| **Host Machine** | Windows PC only (no macOS / Linux VM) |
| **Host OS Result** | **iOS 10.3.4 permanently untethered** (survives reboots with no 7-day re-signing), permanent carrier-lock bypass, working App Store sign-in for compatible legacy apps, and working Apple Music Radio |
| **Dual-Boot Result** | **iOS 6.1.4 (CoolBooter 1.5)**, permanently skips carrier SIM activation across reboots with no SIM interposer, complete with classic skeuomorphic UI and 3D Cover Flow |

---

## 2. Stage 1: iOS 10.3.4 Carrier-Lock Bypass & Permanent Untether

### Step 1: Bypassing the Carrier SIM Lock to Reach the Home Screen (`hacktiv8`)
> **Background**: A **carrier SIM lock** is an old telecom contract restriction—after restoring iOS, the Setup screen refuses to let you reach the Home Screen unless an original carrier SIM (in this case, US Sprint) is inserted. This is completely separate from an Apple ID **Activation Lock**.

After a clean restore to iOS 10.3.4, a carrier-locked iPhone 5 gets stuck on the "SIM Not Supported / Activation Error" screen, making it impossible to even reach the desktop or install a jailbreak. Getting past this gate is the critical first step:
- Used **[`overcast302/hacktiv8`](https://github.com/overcast302/hacktiv8)** on Windows to hacktivate iOS 10.3.4.
- Once bypassed, the phone boots straight to the **iOS 10.3.4 Home Screen** as a Wi-Fi device with no Sprint SIM required (and connecting to iTunes for normal media transfers does not re-lock it as long as you do not erase all content and settings).

### Step 2: Upgrading from Semi-Untethered to Permanent Untether (`procyon`)
> **Background**: A **semi-untethered** jailbreak resets on every reboot and requires re-signing the jailbreak app from a computer every 7 days. An **untethered** jailbreak stays active automatically across reboots just like stock firmware.

After reaching the Home Screen, we bootstrapped Cydia with **`kok3shiX`** and then installed **`procyon untether`** to make the jailbreak permanent:
- **Official Source**: Add `https://lukezgd.github.io/repo/` in Cydia and install **`procyon untether`** (by `staturnz`).
- **Avoid the Namesake Trap**: BigBoss hosts an unrelated 2011 browser app also named `Procyon`. I accidentally installed that one first during testing—double-check the package name and repo before installing.

### Upstream Code Audit Bonus
While reviewing the source code of [`staturnzz/procyon`](https://github.com/staturnzz/procyon) (`untether/src/main.js`) to verify safety, we spotted two typos inside `load_daemons()`:
1. Line 189: `launchctl("unload", "/System/Lisbrary/NanoLaunchDaemons");` (`Lisbrary` instead of `Library`)
2. Line 200: `ls /etc/rc.d | while read item; do /etc/rc.d/$a; done;` (reads into `item` but executes undefined `$a`)

Because line 183 directly runs `/usr/libexec/substrate`, most users never noticed that `/etc/rc.d/*` silently failed to execute. We submitted a clean 2-line bugfix PR upstream ([`staturnzz/procyon#2`](https://github.com/staturnzz/procyon/pull/2)).

---

## 3. Stage 2: CoolBooter iOS 6.1.4 Dual-Boot & DFU-Free Cross-Partition Unlock

This was the hardest technical hurdle—and the most interesting workaround of the entire project.

### Why Standard Methods Failed
Installing secondary **iOS 6.1.4** via **CoolBooter `1.5-release`** on a carrier-locked device leaves iOS 6 stuck on the SIM activation screen. All three common approaches failed on this unit:
1. **Direct SSH into iOS 6**: CoolBooter does not enable OpenSSH inside iOS 6 by default, and you cannot open Cydia while stuck at Setup.
2. **DFU SSH Ramdisk**: Requires Linux/macOS—and on this phone, the aging NAND consistently hangs at `Waiting for NAND` in DFU mode.
3. **Deleting `Setup.app`**: Often causes instability or Recovery Mode loops if not handled cleanly.

### The Solution: Cross-Partition Patching Directly from Host iOS 10
> **How it works**: A CoolBooter dual-boot simply lives on another partition (`/dev/disk0s1s3`) of the same internal storage chip. Because host iOS 10 is already jailbroken with root access, we can skip DFU completely—mount the iOS 6 partition from inside iOS 10, patch **2 bytes** of its activation daemon (`lockdownd`) so it treats the device as hacktivated, and cleanly unmount it.

### Workflow (Over USB SSH from Windows to Host iOS 10)

1. **Verify the secondary partitions exist, mount rootfs, and back up the original binary**:
   ```sh
   # Confirm CoolBooter's secondary partitions exist (typically disk0s1s3 rootfs, disk0s1s4 data)
   ls /dev/disk0s1s*

   mkdir -p /mnt3
   mount_hfs /dev/disk0s1s3 /mnt3
   cp -p /mnt3/usr/libexec/lockdownd /mnt3/usr/libexec/lockdownd.orig
   ```
2. **Apply `hacktiv8`'s 2-byte patch (no re-signing needed)**:
   Pull `/mnt3/usr/libexec/lockdownd` to Windows and apply [`overcast302/hacktiv8`](https://github.com/overcast302/hacktiv8)'s ARM Thumb patch (forcing `should_hactivate = 1`; on this `iPhone5,2` iOS 6.1.4 build, offset `0x1aeae` changes from `02 46` to `01 22`).
   *(Note: CoolBooter's patched iOS 6 kernel already disables code-signature enforcement [AMFI], so patching 2 bytes in-place requires no re-signing. **Do not** run bare `ldid -S` without an entitlements XML, as that would strip `lockdownd`'s original system entitlements.)*
3. **Write back, verify SHA-256 readback, and cleanly unmount**:
   ```sh
   chmod 0755 /mnt3/usr/libexec/lockdownd
   chown root:wheel /mnt3/usr/libexec/lockdownd
   sync
   umount /mnt3
   ```

> [!IMPORTANT]
> Always verify the patched binary's SHA-256 hash after copying it back, and **always run `sync && umount /mnt3`** before rebooting into CoolBooter to avoid HFS+ filesystem corruption.

**Result**: Booting iOS 6.1.4 via CoolBooter skips the carrier lock permanently across reboots with zero DFU or Linux/macOS needed. We also opened an upstream Feature Proposal Issue ([`overcast302/hacktiv8#56`](https://github.com/overcast302/hacktiv8/issues/56)) to discuss supporting this workflow natively.

---

## 4. Stage 3: Restoring iOS 10 App Store & Apple Music Radio in 2026

### Why Legacy App Store Sign-In Breaks
Apple's servers are not completely gone—rather, iOS 10's 2016 authentication handshake no longer satisfies modern Apple ID security requirements, causing "Cannot Connect to iTunes Store" errors right after 2FA verification.

### Verified Working Tweaks
Before signing in, we unpacked each `.deb` on PC to inspect its 32-bit Mach-O slices (`armv7`/`armv7s`) and embedded domains to confirm they only interact with Apple's official authentication endpoints:

| Tweak | Repository | Purpose |
| :--- | :--- | :--- |
| **`GSAConnectionPatch`** | `http://repo.podpod123.com/` | Fixes legacy Apple ID GSA authentication connections |
| **`StoreAuthFix`** | `https://computershik73.github.io/repo/` | Patches App Store / iTunes Store sign-in requests |
| **`Checkmate, Store!`** | `http://cydia.invoxiplaygames.uk/` | Bypasses capability restrictions to download last compatible app versions |

Restart the store daemons after installation:
```sh
killall -9 akd itunesstored appstored storeaccountd
```

### Results & Security Hygiene
- **What Works**: App Store sign-in and downloading previously purchased compatible apps work; **Apple Music Radio** streams cleanly.
- **Security Best Practices**: Removed `OpenSSH` once low-level work was complete, and kept **iCloud sync disabled** on this retro device to keep it isolated from primary devices.

---

## 5. Stage 4: Rescuing the 16GB Rootfs & System Cleanup

> **Background**: iOS splits the 16GB flash into a tiny **system partition (`/`)** for the OS and tweaks, and a larger **data partition (`/var`)** for user apps, media, and CoolBooter. Even with gigabytes free overall, `/` can easily run out of space.

After installing core tweaks, `/` was down to just **17 MB**.

### What Did NOT Work (Lesson Learned)
- **Moving `/Applications/*.app` to `/var/stash/` and symlinking individual bundles**: Tested on iOS 10—`lsd` / `uicache` skips symlinked `.app` bundles inside `/Applications`, making those apps vanish from the Home Screen. Restored immediately.

### What Safely Freed +186 MB
Inspecting `/` revealed over 70 unused foreign language dictionaries in `/System/Library/LinguisticData/`. Keeping Chinese (`zh*`), English (`en*`), Japanese (`ja*`), Korean (`ko*`), and base files (`Info.plist`, `Latn`, `Cyrl`) while removing 71 unused bundles safely brought free rootfs space from **17 MB → 203 MB** with zero side effects.

### Other Fixes Along the Way
- **Broken Camera 3×3 Grid Toggle**: Found `/var/mobile/Library/Preferences/com.apple.camera.plist` corrupted with garbage bytes; backed it up and rebuilt a clean `bplist00` with `CAMUserPreferenceShowGridOverlay = True`.
- **Tweak Architecture Conflicts**: Testing `Moveable9 (1.0.0~beta29-32)` triggered Safe Mode immediately; unpacking the `.deb` revealed newer status-bar hooks conflicting with `Zeppelin` and `BatteryLife`. Always verify version/architecture compatibility on 32-bit iOS.
- **Dead Cydia Sources**: Removed long-dead repositories (`repo666.ultrasn0w.com`, `dora2ios.github.io/repo`) to eliminate refresh errors.

---

## 6. Stage 5: Classic iOS 6.1.4 Setup & 3D Cover Flow

Configured iOS 6.1.4 as a lightweight nostalgic music and collector's environment:
- **Essentials**: Installed `tlsroot.litten.ca` root certificates for modern HTTPS, plus `SIM Alert Suppression` to silence "No SIM Installed" popups.
- **Classic UI & Utilities**: `NCSettings`, `NCMusicGestures`, `BatteryLife`, `iFile`, `IPA Installer`, `AppSync Unified`, and `RetroGram`.
- **Reviving 3D Cover Flow**:
  1. Installed Microsoft Store iTunes on Windows and **enabled "Prevent iPods, iPhones, and iPads from syncing automatically"** before plugging in the device.
  2. Populated complete ID3 metadata (artist, album, cover art) on MP3 tracks before transferring (I also wrote a small helper tool to organize track metadata and artwork automatically, though it is not published on GitHub for copyright reasons).
  3. Open the stock iOS 6 Music app and rotate the phone to landscape—classic **3D Cover Flow** is back.

---

## 7. Appendix: Hardware Inspection & Random Black-Screen DFU Forensics

Midway through testing, the phone randomly went black while sitting idle at ~60% battery and showed up on PC in DFU mode (`PID_1227`). Instead of guessing whether tweaks or the battery were to blame, we checked the hardware directly:

1. **IOKit Hardware Audit (`ioreg -lw0` / `IODeviceTree`)**:
   - Confirmed original 2013 Foxconn Zhengzhou motherboard, original Sony front/rear cameras, and SanDisk 16GB NAND; only the battery was aftermarket (124 cycles, ~84% health).
2. **Kernel Panic Log Forensics (`/var/mobile/Library/Logs/CrashReporter/panic-*.ips`)**:
   - Found the exact smoking gun:
     ```text
     WMR_PANIC: "Sequencer Timeout!" drivers/apple/h2fmi/fmiss_ppn.c:431
     ```
     alongside a `CRC ERR!` entry.

> **Diagnosis**: `h2fmi` / `WMR_PANIC` is an Apple flash storage (NAND) controller error. That confirmed the occasional black-screen DFU drops were caused by **intermittent read/write timeouts on a 14-year-old aging NAND chip**—not tweaks or battery health—and also explained the `Waiting for NAND` hangs seen in DFU mode. Knowing the root cause lets us treat it realistically as a fun retro collectible without storing critical data on it.

---

> If these notes helped you with your own legacy iPhone project in 2026, feel free to leave a Star ⭐ or open an Issue!
