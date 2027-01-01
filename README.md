# TB371FC Fedora — a superior machine

Lenovo Xiaoxin Pad Pro 12.7 (2023), model **TB371FC** (Snapdragon 870 / SM8250),
running **Fedora 45 + GNOME** as its main system instead of ZUI.
Verified on real hardware on 2027-01-01.

> The hardware was always this good. The stock software was holding it back.

## Credit first — this stands on cyjin-yl's work

Almost everything here is possible because of
**[cyjin-yl/tb371fc-mainline](https://github.com/cyjin-yl/tb371fc-mainline)**:
a mainline-kernel port (Linux 7.3.11, 97+ device patches), a Rust boot menu,
sensor-hub support, camera softISP work, speaker DSP, fingerprint driver,
NPU work, SELinux policy and a Fedora rootfs — months of hardware debugging
by one person, doing what the vendor never did. Respect.

This repo only documents how one owner installed, tuned and fixed the last
few percent on top of that work. Start upstream, not here.

## Result (verified on device)

- True **144.15 Hz** display (2944×1840), touch, pen pressure + palm rejection
- Four speakers (genuinely excellent), dual microphones
- Both cameras, correct orientation, ~30 fps, incl. Google Meet in Chromium
- Wi-Fi, Bluetooth, dock keyboard/touchpad, cover close/open, auto-rotation,
  auto-brightness, suspend/resume, battery reporting (90% health)
- SELinux **Enforcing**, 0 failed units, ~1.8 GiB RAM idle, ~4 GiB system on disk
- Android still installed and untouched except `recovery_a`; boot menu can
  return to it any time
- GeForce Now in Chromium: 19.8 ms average ping, 0% packet loss on Wi-Fi —
  an ideal cloud-gaming client at 144 Hz

## How it was done

1. **Kernel/image:** cyjin `v7.3.11-tb371fc.97` prebuilt kernel + fresh
   ramdisk/boot menu, firmware extracted from the owner's own tablet
   (proprietary firmware is never redistributed — extract your own).
   Image written to **`recovery_a` only**, exact length, tail bytes
   (boot-menu settings + AVB) preserved and read-back verified.
   `boot_a`, `super`, `userdata` untouched. Rollback = restore the backed-up
   stock `recovery_a`.
2. **Root on SD card:** GPT, 32 GiB exFAT boot partition + btrfs
   `fedora-root` (zstd:1, async discard/TRIM works). Internal UFS untouched,
   so Android remains a full fallback.
3. **Autoboot:** persistent bare `boot-recovery` in the first 32 bytes of
   `misc` (BCB) makes every power-on enter the boot menu, which defaults to
   Fedora after 5 s. Misc backed up first. Android reachable from the menu.
4. **SELinux:** permissive first boot → label → fix the three `unlabeled_t`
   files created after labelling (`restorecon`) → enforce. Zero denials.
5. **Sensors hub:** extracted sensor config/registry from Android (registry
   is factory calibration — device-local, never publish), built
   `tb-sensors` + patched `hexagonrpcd`, relabelled registry for SELinux.
   Hall/accel/gyro/mag/ambient-light all present; cover + rotation work.
6. **Touch fix:** prebuilt rootfs shipped an old unconditional libinput
   calibration matrix, but the current kernel DT already swaps X/Y — double
   rotation caused offset taps. Installing the repo's conditional udev rule
   (matrix only when DT swap absent) fixed it.
7. **Camera orientation fix:** frames were already upright; DT rotation
   metadata (front 270°, back 90°) made apps rotate the preview sideways.
   Fix is a small libcamera patch reporting `Rotate0`
   ([`tb371fc-camera-v2.patch`](tb371fc-camera-v2.patch)), built with EGL/GPU
   debayer, package pinned against dnf overwrite, stock rollback kept.
   Known residual: rapid camera stop/start (e.g. Meet "reframe") can rarely
   crash WirePlumber via a queued-requests assertion in softISP — generic
   upstream race, auto-restarts, workaround is toggling camera/rejoining.
8. **Power:** auto profile — Performance on charger (144 Hz needs it),
   Balanced on battery, low-battery throttle guard.
9. **Desktop:** Dash to Panel bottom shelf, ChromeOS-style: show-apps +
   taskbar centred as one group (hide left/center boxes or they push it
   off-centre), 48 px, dot indicators. Single workspace. Japanese input
   (ibus-mozc). Internal UFS partitions hidden from Files via
   `UDISKS_IGNORE` udev rule scoped to the UFS controller.
10. **No-password account:** autologin + NOPASSWD sudo works in terminal,
    but GUI Settings unlock (polkit) fails with an empty password. A polkit
    rule allowing the owner user fixes GUI admin. Accepted risk at home;
    add password/encryption before travel.
11. **Updates discipline:** never plain `dnf upgrade`. A wrapper snapshots
    btrfs first, updates, then verifies failed units, SELinux and that
    patched packages (libcamera, hexagonrpc, libssc, iio-sensor-proxy,
    kernel) were not overwritten (dnf excludes + hash check).
12. **Backup:** btrfs send snapshot, split + checksummed, copied off-card.
    Restore rehearsal still owed — do yours before you need it.

## Honest limits / untested

- Netflix: Chromium has no Widevine CDM on Fedora; Firefox plays at
  Widevine L3 (~720p). Widevine L1 was lost at bootloader unlock, forever.
- Waydroid: blocked — kernel has no Android binder IPC. Rebuilding the
  kernel with binder enabled is the planned fix, bundled with moving root
  to internal UFS (faster than SD) in one planned session.
- Fingerprint: driver exists upstream, skipped by choice.
- USB-C DP-out / headset / host, pen tilt, charging-rate and overnight
  suspend-drain measurements: untested at time of writing.
- SD card is the wear item; keep the off-card backup current.
- A LineageOS build for this tablet continues in the background as a
  community/guide project — with Fedora in hand it has near-zero daily
  merit for this owner.

## Risks

Unlocked bootloader warning at boot is drawn by `abl` — do not patch it.
Never write `abl`/`xbl`/`boot`/`super`/`userdata` for this setup, never
relock, never switch slots casually. Flashing is joint, backed-up,
hash-verified work. Your tablet, your risk.

## Licence

Documentation in this repo: CC BY 4.0. The libcamera patch is LGPL-2.1+
like libcamera itself. Upstream work keeps its own licences — see
[cyjin-yl/tb371fc-mainline](https://github.com/cyjin-yl/tb371fc-mainline).
No proprietary firmware, calibration data or device identifiers are
included here, ever.
