# Tested scope

Updated **2026-12-23**. Current stable release: **0.3.1**. [Machine-readable evidence](validation/0.3.1.json).

## macOS 27.3 (26C62) · 0.3.1 build 11

The final signed app passed all 12 disposable-image checks with macFUSE 5.4.0. The helper confirmed write readiness. The same app before signing the reduced validation resource was tested on an external NTFS drive for writing, same-folder copying, Unicode renaming, readback and read-only remounting. The helper and NTFS engine are unchanged. Clean-machine installation and all device and metadata combinations remain unverified.

## macOS 27.2 post-upgrade feedback

Update on **2026-10-28**: the author confirmed successful operation after upgrading the local Mac to **macOS 27.2 (26B123)**. The installed app is still **0.3.0 (build 10)** and its executable matches the published build. This is post-upgrade user feedback; a twelve-check self-test export and itemized physical-disk test report have not been collected for this OS. It does not validate every macOS 27 build, chip or device.

[Supplemental feedback record](validation/2026-10-28-macos27.2-feedback.json). The installer, eligibility range and safety checks are unchanged.

## October 15: detailed macOS 26.6.2 validation

| Check | Actual result |
| --- | --- |
| Environment | Local Apple Silicon Mac, macOS 26.6.2 (25G83), macFUSE 5.4.0 |
| Installation/signature | All-in-One PKG upgrade passed; installed payload matched the signed build; matching macFUSE retained |
| Activation | Correct NTFSM2 machine-bound code accepted; signed code for another Mac and legacy NTFSM1 rejected; independent helper gate passed |
| Automatic image chain | All twelve checks passed; root backend status independently confirmed |
| Finder copy regression | Old failure reproduced in a disposable image; patched Foundation and same-directory Finder copies passed |
| Additional real-drive test | Final installed build duplicated the previously failing file on the 1 TB Drive with Command+C / Command+V; the duplicate persisted, original and duplicate hashes matched, and the user separately tested and confirmed the fix |
| UI/localization | Successful self-test banner hidden; 172 English/Chinese translation keys and format arguments verified |
| Code tests | 8 XCTest, 21 Swift Testing and 26 Python tests passed; 1 independently configured integration test skipped and the installed complete image chain separately exercised |

The twelve image checks cover ordinary-user read/write, same-volume copies of an empty-FinderInfo file into the same and a Unicode directory, root raw FD writing, wrong registry/NTFS-serial rejection, daemon restart recovery, same mount source, process identity, real read-only EROFS, unchanged read-only image hash, independent readback and normal eject. Only self-created disposable images are used.

## Historical scope

Older 0.2.x builds were installed on two Apple Silicon Macs running 26.6.2 (25G83), including an M3. A 1 TB drive and an 8 GB MBR USB drive without a UUID have records for writing, Unicode names, renaming, read-only rejection and normal eject. Version 0.2.5 passed UUID-less automatic writing and Finder reconnection. These are historical results, not a claim that 0.3.0 was re-tested on every one of those devices.

## Eligibility and remaining limits

Apple Silicon (including the M5 architecture) on macOS 26.4–27.x may attempt per-Mac self-test without an exact-build install whitelist. This is not proof of every chip/system/device combination. Complete itemized evidence on macOS 27.2, other macOS 27 builds, a dedicated M5 Mac, clean-machine package-only extension registration, long-term multi-Mac stability and all metadata operations remain pending.

Actual OS build, code, policy and dependency changes invalidate the root-owned receipt and require retesting. Historical 25G83 evidence is unchanged. Signature, dependency hash, disk identity, dirty-volume and hibernation checks remain enforced. TUXERA_NTFS is another driver's mount and does not validate this app.

The app uses Apple Development signing. The outer PKG is unsigned and unnotarized; first use may require separate Open Anyway and OS permission approvals.

[Latest release](https://github.com/ebrx/ntfs-for-mac-releases/releases/latest) · [Installation](INSTALLATION.en.md) · [Activation/feedback](ACTIVATION.en.md) · [中文](TESTED.md)
