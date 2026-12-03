## 🚀 TEESimulatorTS 5.2

## ✨ What's new

This release merges in upstream JingMatrix/TEESimulator's large "late-load mode and improved RKP
keyboxes support" update, reconciled with everything this fork already carries.

- **⚡ Hot-swap / late-load mode.** The module can now be armed, updated, or disarmed on a running
  system without a reboot. A fresh install applies immediately when the environment supports it
  (`hotinstall.sh`), and `late-load.sh` lets you arm it by hand (`su -c
  /data/adb/modules/teesimulatorts/late-load.sh`) any time afterward — handy right after flashing,
  or after disabling a conflicting module like TrickyStore without wanting to reboot twice.
- **🔍 Much deeper RKP keybox inspector.** Keyboxes are now parsed far more thoroughly, including
  the CBOR-encoded RKP `provisioningInfo` blob: subject/authority key identifiers, declared key
  usages and constraints, CRL and AIA endpoints, and the full certificate chain are all shown, not
  just pass/fail health. Our own additions — automatic backup keybox, and the 14-day
  expiry warning chip — sit on top of this unchanged.
- **🧩 Profile defaults can now be sourced from the keybox itself**, in addition to harvesting them
  from the device, where the keybox's own provisioning info disagrees with (or is more precise
  than) what's on the phone.
- **🛠️ Live, scoped system-property writes.** A new property store can now reset patch-level/OS-
  version properties live (via `resetprop`) for consistency with the active profile. This is
  strictly limited to patch-level and OS-version fields — it does not touch verified-boot-state,
  bootloader-lock, or vbmeta properties, so it stays well clear of anything that would misrepresent
  real device lock/verification state.

## 📦 Also still here (5.0 – 5.1)

- Automatic backup keybox, the 14-day keybox-expiry warning (now also shown alongside the new
  inspector detail), one-tap "load current" for patch levels, deeper TrickyStore migration on
  first install, and the `TEESimulatorTS` naming/packaging — see this fork's repository for the
  full history.

## 💬 Feedback

Please open issues on this fork's repository. Upstream's own highlights (reference KeyMint TA,
profiles, Android 10–17 support, patch mode by default) all still apply unchanged — see
[JingMatrix/TEESimulator](https://github.com/JingMatrix/TEESimulator) for the full story of 4.0,
the base this release is built on, and for the late-load/keybox-inspector work this release merges
in.
