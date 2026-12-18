# Unofficial builds for the Galaxy S10 (beyond1lte) and Galaxy Tab S6 Lite (gta4xlwifi)

**Unofficial test builds** of LineageOS and Evolution X for

- **Samsung Galaxy S10** (`beyond1lte`, SM-G973F)
- **Samsung Galaxy Tab S6 Lite Wi-Fi** (`gta4xlwifi`, SM-P610)

Downloads are attached to the [Releases](../../releases). This repository contains **no source code**, only the builds and these notes.

> ⚠️ These are test builds for a small group of testers. Use at your own risk and make a backup first.

## Variants

| Variant | Contents |
|---|---|
| `…-MindTheGapps.zip` | LineageOS with Google apps (MindTheGapps) |
| `…-vanilla.zip` | LineageOS without Google apps |
| `EvolutionX-….zip.part1` + `.part2` | Evolution X (with Google apps), split in two parts – see the release notes for how to join them |

Each variant has a matching `recovery-….img`, `vbmeta-….img` and `.sha256sum`.

## Installation (short)

1. Unlock the bootloader (OEM unlocking in developer options, then in download mode).
2. Boot into **download mode** and flash the matching `recovery-….img` and `vbmeta-….img`, e.g. with Heimdall:
   `heimdall flash --RECOVERY recovery-….img --VBMETA vbmeta-….img --no-reboot`
3. Boot straight into **recovery** (S10: Bixby + Volume up + Power; Tab: Volume up + Power).
4. First install or switching between LineageOS and Evolution X: **Factory reset → Format data**.
5. **Apply update → Apply from ADB**, then on your PC: `adb sideload <zip>`
6. Reboot.

Verify the checksum before flashing: `sha256sum -c <file>.sha256sum`

## Updating (already on one of these builds)

No Odin/Heimdall needed:

1. Reboot to **recovery**.
2. If the release has a new recovery/vbmeta: **Advanced → Enter fastboot** (fastbootd), then on your PC:
   `fastboot flash recovery recovery-….img`
   `fastboot flash vbmeta vbmeta-….img`
   then **Reboot to recovery** so the new recovery is used.
3. **Apply update → Apply from ADB** → `adb sideload <zip>` → reboot.

Only the very first install from Samsung stock firmware needs download mode (Odin/Heimdall), because Samsung's bootloader has no fastboot.

## Notes

- LineageOS and Evolution X builds are signed with **different keys**. Switching between them requires **Format data**.
- Updates within the same variant can be sideloaded without losing data.

## Credits

These builds are based on the work of many people, see the release notes. Special thanks to **LineageOS**, **Linux4** for the device trees, and everyone whose commits are included.
