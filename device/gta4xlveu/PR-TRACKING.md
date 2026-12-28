<!-- SPDX-License-Identifier: MIT -->
# gta4xlveu (Galaxy Tab S6 Lite 2022) port and PR tracking

Living tracker for the SM-P613 port, so work can be picked up from any machine.
It records what is built, what is pushed, what is still open, and which pull
request each change belongs to. Details and hardware evidence stay in
[NOTES.md](NOTES.md) and [PORT-PLAN.md](PORT-PLAN.md).

Last updated: 2026-12-28.

## Branches and build commands

| Where | Branch | Purpose |
| --- | --- | --- |
| `hashmap0x01/omamobile` (fork of `omamobile/omamobile`) | `gta4xlveu-device-package` | Device package, device docs, `device/gta4xlveu/kernel.config` |
| `hashmap0x01/linux-omamobile` (fork of `omamobile/linux-omamobile`) | `gta4xlveu-bringup` | Integration branch: all board patches, port fixes, S Pen and camera DT nodes, GC5035 and CAMNOC reset. Contains one aggregated fix commit; split it per topic before opening upstream PRs. |

```sh
cd omamobile
packages/omamobile-device-gta4xlveu/test/all
tools/pr-check origin/main HEAD
tools/build-packages --local gta4xlveu packages/omamobile-device-gta4xlveu

DEVICE=gta4xlveu KERNEL_OUT=$PWD/../out-gta4xlveu bin/omamobile kernel
# output: ../out-gta4xlveu/arch/arm64/boot/Image.gz,
#         ../out-gta4xlveu/arch/arm64/boot/dts/qcom/sm7125-samsung-gta4xlve.dtb
```

On the laptop the kernel worktree is `linux-omamobile` checked out at
`gta4xlveu-bringup`; the kernel build needs `device/gta4xlveu/kernel.config`.
`tools/build-packages --local` needs `bsdtar` (a user-local copy works) and
`qemu-aarch64` binfmt.

## Status at a glance

| Stage | State | Notes |
| --- | --- | --- |
| M0 descriptor, notes, plan | done, pushed | branch `gta4xlveu-device-package` |
| M1 first light, USB, SSH, read-only storage | done on out-of-tree kernel | needs re-check on the in-tree kernel |
| M2 root on `userdata` | done with tablet's own guard | shared guard not ported |
| M3 display, GPU, touch, shell | done on out-of-tree kernel | re-check on the in-tree kernel |
| M4 Wi-Fi, Bluetooth, speakers, mic, S Pen, front camera | done on out-of-tree kernel | S Pen and front camera move into the board DTS (this change) |
| M5 board DTS and drivers in `linux-omamobile` | **builds and pushed, PR split started** | 30 commits on `gta4xlveu-bringup` (head `592ebb44a`): 25 board patches, 16 fixes, 4 S Pen/camera commits. Topic branches `gta4xlveu-k1-platform` and `gta4xlveu-k2-gpu` pushed. No upstream PR yet |
| M6 `omamobile-device-gta4xlveu` package | built, pushed on branch | `0.2.11-1` built and signed locally; not proposed upstream until M5 lands |
| M7 §3.1 entry, shared guard, install path | **blocked** | see below |
| M8 charging, suspend, headset, rear camera, sensors | not started | see below |

## Pull requests to open

Status values: **drafted** (local commit exists), **pushed** (on the fork
branch), **open** (PR submitted), **merged**, **blocked**.

### `omamobile/omamobile`

| ID | Topic | Changes | Status | Notes / next step |
| --- | --- | --- | --- | --- |
| O1 | Device package + docs + kernel config | `packages/omamobile-device-gta4xlveu/`, `docs/DEVICES.md`, `device/gta4xlveu/PORT-PLAN.md`, `device/gta4xlveu/kernel.config` | pushed on `gta4xlveu-device-package` | Wait for M5 kernel PR before proposing upstream. Re-run package tests and `tools/pr-check`. |
| O2 | PR tracking + plan status | this file and plan checkboxes | local | Include in O1 or its own docs commit. |
| O3 | `CONTRIBUTING.md` §3.1 single-slot entry | boot partition(s), button sequences, backup and restore, §3.1 rules | **blocked** | Needs maintainer agreement and the safety checklist below. |
| O4 | Shared storage guard + initramfs for single-slot UFS | `initramfs/init`, guard allowlist, rescue policy | not started | Depends on O3 and M5. |

### `omamobile/linux-omamobile`

The integration branch has all of these together. Before opening PRs, split the
single aggregated fix commit (on top of the 25 board patches) into the topic
rows below, keeping original authors and adding human `Signed-off-by` lines
only where the author/owner signs off. Run `tools/kernel-pr-check --build`.

| ID | Topic | Rough contents | Status | Depends on |
| --- | --- | --- | --- | --- |
| K1 | SC7180/SM7125 platform plumbing | `pd-mapper` CDSP domain + SM7125, `tzmem` SM7125 disable, `qcom-wled` irq fix, `hci_qca` memdump/keep-awake fix, `gpi` DMA fix, `qrtr` HELLO ordering | pushed as `gta4xlveu-k1-platform` (7 commits) | none. `kernel-pr-check`: needs author/owner `Signed-off-by` on 4 commits and a trailing-whitespace fix in the `qcom-wled` patch |
| K2 | A618 GPU | speedbin `0x9f`, ZAP firmware name, `hwcg`, `sc7180` GPU speed bin | pushed as `gta4xlveu-k2-gpu` (4 commits) | none. `kernel-pr-check` passes policy, sign-offs and checkpatch (only missing-description warnings); `--build` check pending |
| K3 | Display | BOE TV104WUM + DCS backlight in `panel-himax-hx83102`, `isl98608` regulator, panel reset/supply deletion and MDSS core reset for gta4xlve | pushed, needs split | K1 where the panel depends on DT nodes |
| K4 | Touch + S Pen | himax SPI transport / `hx83102e`, Samsung 80-byte report fix, Wacom W9021 support, touch and S Pen DT nodes | pushed on integration branch, needs split | K3 |
| K5 | Audio | `sc7180` CDSP/GPI/sound nodes, `sm8250` MI2S clock/frame-layout fix, `tas2562` shutdown GPIO deferral, WCD938X | pushed, needs split | K1 |
| K6 | Front camera | CAMSS SC7180/SM7125, `camcc-sc7180` CAMNOC reset, `gc5035` sensor driver + bindings, camera DT node | pushed on integration branch, needs split | K1, K3 |
| K7 | Battery and charger telemetry | SM5714 fuel gauge/charger driver, read-only diagnostic profile, ADC thermistor temperature, units/capacity fix | pushed, **charging policy not included** | K1 |
| K8 | SM7125 Samsung board DTS | `sm7125-samsung-common.dtsi`, `gta4xlve.dts`, a52q/a72q DTS (split if reviewers prefer), USB2 LPM tuning | pushed on integration branch, needs split | K2-K7 |

No upstream PR is open yet. The fork branches are public for early review and
for picking up the work elsewhere.

## What to build next / what not to build yet

### Next (do in this order)

- [x] Finish the kernel build with the S Pen and camera DT nodes;
  `sm7125-samsung-gta4xlve.dtb` rebuilt cleanly and `CONFIG_VIDEO_GC5035`,
  `CONFIG_I2C_QCOM_CCI`, `CONFIG_VIDEO_QCOM_CAMSS`, `CONFIG_DRM_PANEL_HIMAX_HX83102`
  and `CONFIG_SND_SOC_WCD938X` are built in.
- [x] Run `dt-validate` on `sm7125-samsung-gta4xlve.dtb` against the new
  `galaxycore,gc5035` and `qcom,sc7180-camss` bindings: zero errors. The
  GC5035 example binding compiles and validates. (`dt_binding_check` was run
  with a local `dtschema` venv; the container has no `dt-schema`.)
- [x] Commit the S Pen/camera/binding/CAMNOC additions to `linux-omamobile` on
  `gta4xlveu-bringup` and push (`592ebb44a`, 30 commits total).
- [x] Commit this tracker and the plan status to `gta4xlveu-device-package` and push.
- [x] Split out **K1** (`gta4xlveu-k1-platform`) and **K2** (`gta4xlveu-k2-gpu`),
  pushed to the fork. K1 needs author/owner `Signed-off-by` and a whitespace
  fix; K2 passes sign-off/checkpatch policy.
- [ ] Split the remaining topics K3-K8 into branches and open upstream PRs.
  `tools/kernel-pr-check` still reports the expected missing human
  `Signed-off-by` on commits from the port that the owner/contributors must sign.
- [x] Make `SND_SOC_SM8250` built in: disable `SND_SOC_QDSP6_USB` so
  `SND_SOC_QCOM_OFFLOAD_UTILS` stays off; config now reads `=y` (final rebuild
  pending confirmation).
- [ ] Install the built device package on the tablet and run `tools/phone-smoke`
  (read-only) to verify the package on hardware.
- [ ] Complete the three safety prerequisites below before any M7 work.

### Safety prerequisites for M7 (do not skip, do not automate)

- [ ] Copy the four missing partitions (`sdc1`, `sdc2`, `sdd3`, `sde36`) to the
  offline backup and verify both reads.
- [ ] Re-download and verify the stock firmware for `P613XXS8CYE1`, write down
  the step-by-step restore and rehearse it.
- [ ] Decide and record the install route (Heimdall/Download Mode vs fastboot),
  writable boot partitions (`boot`; `dtbo` open question), button sequences,
  and the initramfs no-USB-host rescue policy. Get the maintainer's agreement
  on the `CONTRIBUTING.md` §3.1 entry before enabling writes.

### Not started / do not claim yet

- [ ] Managed charging. The SM5714 charger patch is telemetry-only and removes
  inherited charge-control writes; it does **not** provide current, thermal,
  voltage, termination or watchdog policy. The tablet stays "attended charging
  only" until a real charging driver/policy is written and tested.
- [ ] Rear camera (Samsung S5K4HA).
- [ ] Headset jack and headphone detection.
- [ ] Suspend (currently disabled by the device package), sensors/rotation,
  buttons (`gpio-keys` presses not recorded), 24-bit speaker audio, GNSS, microSD,
  USB host, palm rejection, long-session stability.
- [ ] USB link idle-drop fix beyond the package's keepalive.

### Explicitly out of scope for now

- Shared storage guard/installer integration until §3.1 is agreed.
- Any change to `persist`, `efs`, `sec_efs`, `modemst*`, `fsg`, `fsc`, `param`,
  `steady`, `persistent`, `devinfo`, `vbmeta*`, or LUNs `sdb`-`sdf`.
- Flashing or writing to the tablet in automated tooling.

## How to pick this up from another machine

1. Clone both forks: `hashmap0x01/omamobile` at `gta4xlveu-device-package` and
   `hashmap0x01/linux-omamobile` at `gta4xlveu-bringup`.
2. Read `device/gta4xlveu/NOTES.md` and `PORT-PLAN.md` first; they carry the
   hardware evidence and the safety rules.
3. Build the kernel with `DEVICE=gta4xlveu KERNEL_OUT=... bin/omamobile kernel`
   after placing `omamobile` alongside `linux-omamobile` and setting
   `KERNEL_DIR` in `omamobile.local.conf`.
4. Update this file when a PR opens, merges, is split, or a blocker changes.
