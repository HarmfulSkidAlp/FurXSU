# FurXSU

Hei FurXSU is a root solution and system utility for Android built on **APatch** and **KernelPatch**, designed as a **KernelSU** alternative for older kernel versions and distributed exclusively as APK releases.

> **Note:** FurXSU is **closed-source**. Source code and local build scripts are not published; releases are provided solely as prebuilt APK packages.

---

## Overview

FurXSU brings root management and system utility capabilities to older Android devices by building upon **APatch** and **KernelPatch** rather than relying on newer KernelSU kernel requirements.

* **APatch & KernelPatch Base:** Combines APatch-style root management with KernelPatch capabilities for older kernel versions.
* **APK-Only Distribution:** Distributed directly via APK releases for straightforward installation and updates.

---

## Release & Source Policy

* **Closed Source:** The source code for FurXSU is proprietary and closed-source.
* **APK Releases Only:** Only compiled APK builds are published in the **Releases** section—there is no source tree to compile from scratch.

---

## Installation

1. Download the latest **FurXSU** `.apk` file from the **Releases** tab on this repository.
2. Transfer the APK to your Android device (if downloaded on a computer) and allow installation from unknown sources if prompted.
3. Install the APK and follow the in-app setup instructions for your patched boot/kernel image.
4. Reboot the device and clear app storage & cache. Verify the root status inside the FurXSU app.

---

## Disclaimer

Modifying system or boot partitions and granting root access carries inherent risks, including bootloops, data loss, or bricked devices. Always back up important data before proceeding, and use FurXSU at your own risk.

---

## Credits & Upstream Projects

* **APatch** — Upstream root solution base.
* **KernelPatch** — Kernel-level patching foundation.
* **KernelSU** — Reference/inspiration in the Android root ecosystem.
