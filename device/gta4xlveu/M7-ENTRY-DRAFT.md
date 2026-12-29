<!-- SPDX-License-Identifier: MIT -->
# gta4xlveu proposed §3.1 entry and M7 notes (not agreed yet)

Status (2026-12-29): **proposal for the maintainer; do not add this to
`CONTRIBUTING.md` and do not change `device/gta4xlveu/device.conf` until the
maintainer agrees.** This is the draft the port needs for the single-slot
Samsung Galaxy Tab S6 Lite 2022 Wi-Fi (`gta4xlveu`, SM-P613, SM7125).

## Proposed entry for CONTRIBUTING.md §3.1 "Phones with an entry"

| Device | Boot partition the installer may write | Fastboot by buttons | Forced restart |
| --- | --- | --- | --- |
| Samsung Galaxy Tab S6 Lite 2022 Wi-Fi (`gta4xlveu`) | `boot`, plus `dtbo` once at install: Samsung's ABL needs the fixup overlay that fits the mainline device tree, so `dtbo` is written when switching from stock to Omamobile and is not rewritten by ordinary kernel updates. `userdata` is the Arch root. | Not used for now: the bootloader answers `fastboot getvar` (empty `product`), but `fastboot boot`/`fastboot flash` are untested and no button sequence is confirmed. Use Download Mode: with the tablet off, hold Volume Up + Volume Down and connect USB, then press Volume Up at the warning (owner has done this by hand; confirm the exact steps before relying on it). | Hold Power + Volume Down until the screen goes black, then release (confirmed under Android). |

Safety details that must accompany the entry:

- Never write `efs`, `sec_efs`, `persist`, `modemst1`, `modemst2`, `fsg`, `fsc`,
  `param`, `steady`, `persistent`, `devinfo`, `vbmeta*`, or anything on
  `sdb`-`sdf`.
- Full read-only backup of every partition except `userdata` and `super`
  (including `sdc1`, `sdc2`, `sdd3`, `sde36`) before any write, verified by a
  second read (done by the original porter; see NOTES).
- Stock firmware `P613XXS8CYE1` downloaded and verified; the way back written
  down and rehearsed before flashing.
- Never relock the bootloader with a non-stock image.

## Shared storage guard (proposal)

Starting point suggested by the original porter and matching the shared guard
reading:

- `UFS_RW="userdata"` only while Omamobile runs; every boot partition,
  calibration partition and other LUN stays read-only. With no slot suffix the
  shared `initramfs/init` already maps no boot partition into the allowlist and
  logs "no slot suffix ... userdata writable"; the offline test
  `tests/storage-guard` now covers this exact single-slot, `userdata`-only case
  and confirms only `userdata` is writable and `/dev/sda` is removed.
- `boot` and `dtbo` stay read-only during normal operation; kernel/DTBO writes
  happen only in Download Mode/recovery, not from the running system. (If a
  self-update path is wanted later, that needs a separate allowlist extension
  and §3.1 agreement.)
- Pack-time `bin/omamobile` still requires slot-form boot images in `UFS_RW`
  and `BOOT_METHOD` values; descriptor/tool support for a single-slot install
  path is not implemented yet and stays off (`BOOT_METHOD=ram-only`) until the
  entry is agreed. The offline guard change is ready for review; the install
  tooling change is the next M7 step.

## Initramfs without a USB host (proposal)

On a single-slot device a kernel panic restarts the same image; there is no
stock slot A to fall back to. The shared initramfs must therefore:

- not panic or reboot-loop merely because no USB host is attached; Omamobile
  should boot from `userdata` normally with the screen available;
- keep USB gadget/SSH available when a host is present;
- if `userdata` cannot be opened, stay in the initramfs with a visible/rescuable
  state (no automatic wipe, no arbitrary write) and log the reason, rather than
  rebooting forever; any retry limit / rescue shell behaviour must be agreed
  with the maintainer before first install.
- Keep `INITRAMFS_USB_RECOVERY=no` for this descriptor until that policy is
  reviewed.

## Open questions for the maintainer

1. Is the §3.1 entry above acceptable, including `dtbo` written once at install
   with the stated reason?
2. Is `UFS_RW=userdata` while running acceptable for the shared guard and for
   the entry, with `boot`/`dtbo` read-only during operation?
3. Is Download Mode/Heimdall the install route for now (bootloader fastboot
   `product` is empty; fastboot flash/boot untested)?
4. What exact no-USB-host behaviour is required in the shared initramfs for a
   single-slot tablet (retry count, rescue shell, or something else)?
5. May the unlocked test tablet be used for attended test boots / initramfs
   tests before the entry is merged, or must everything wait for the entry?
