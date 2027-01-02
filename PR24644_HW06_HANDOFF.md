# Tab5 PR02 HW06 — 共通基盤引き継ぎ (2027-01-02 JST)

## 正本
- Repository: Layer812/nuttx
- Common integration branch: work/tab5-pr02-pr24644-hw06
- Source commit: 7f4f9453b4c563848a61351b288032745162540e
- Board base: 5ffd91fca07dfce6d1362e4f6d88678ffe790c17 (#24489)
- Existing #24487 + #24488 baseline: e07743d2d566279f237996be44bfc16c8cd78c40
- #24644 upstream merge: ea6d01e4e29516cc7fd5b7414e145ca60d8c7f12
- Target file: drivers/mmcsd/mmcsd_sdio.c
- Exact HW05 preimage: 3e17e664b68712789e3ca1a90b4fe7c2e94a0bd7
- HW06 postimage blob: 5ee69ea13de391beb29fb9d46813427607e56545 (equals upstream merged file)
- Delta from HW05 baseline: one file, +5/-1; guard declaration, definition and callback registration with CONFIG_SCHED_HPWORK.

## 実機確認
COM6, Tab5 ESP32-P4 rev1.3, 16MB, APP-only 0x2000.
- RO sdmmc_native: -Wno-cpp -Werror build/link/image PASS, 297156 bytes, flash hash verified, NSH, FAT mount and read of RW-created test file after firmware replacement PASS.
- RW sdmmc_native_rw: same build flags, 304792 bytes, SHA256 d23927768f29fb39604bd0de0ed4886028a405b26c427565aec6b98fa80944c0, flash hash verified, NSH, FAT mount and directory read, new test file creation/read, unmount/remount/read PASS.
- Existing NSH did not include sync command; successful unmount/remount and subsequent RO boot confirmed the test file survived. Do not claim power-loss safety, HPWORK-enabled hardware test, RO write-rejection or endurance qualification.
- Automated serial monitor produced a false FAT-mount failure on a duplicate prompt. Manual NSH logs confirmed mount. No guest/application qualification inferred.

## 各プロジェクトの採用手順（bsdM5, X68KTab, MEJA500, Pyxel Tab5, Nano-X/NX11, NxT/Chico/Creative Lab）
1. Keep each project's latest verified source and existing RO/RW policy, shared-host arbitration, display, USB, Wi-Fi, and performance paths. Do not change project-specific behavior.
2. If the current MMCSD file already equals the expected appropriate postimage, do not apply the patch twice. If it is an older downstream variant, replay ONLY the four exact #24644 hunks and verify the pre/post diff, preserving all downstream changes. If the context conflicts, HOLD and request review; never replace the full driver to force a hash match on a different variant.
3. For the exact HW05 baseline, compare to the pinned blob before/after; obtain the patch from source commit 7f4f9453b4c563848a61351b288032745162540e, parent e07743d2d566279f237996be44bfc16c8cd78c40.
4. X68KTab's earlier staged PR02/PR03 variant has a distinct approved MMCSD pair (dc2bea67adfb0877217158ab40f6a798b9f6e2b1 -> 72b036742a39782cf01e5f5b4fee5513e3fc4f7a); verify it rather than overwriting with HW06 bytes.
5. Build locally from new source; do not reuse BIN/ELF, fetch the full upstream tree, introduce new SD code, run GitHub Actions, or write real hardware in unattended dot. Distinguish build PASS from project-level hardware PASS. Preserve paused project state.
