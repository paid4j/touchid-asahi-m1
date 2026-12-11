# touchid-asahi-m1

Touch ID / SEP support for the 2020 M1 MacBook Air (J313, T8103, sepOS 13.5), based on `AsahiLinux/linux` commit `6ba0637`.

Ports SEP support from `aurora-silicon/linux`, adds J313 Mesa/SPI2 support, and enables XART-protected keybag operations.

## License

Original project material, including the standalone `userspace/systemd/aurora-sep-load`
script, is licensed under the [GNU Affero General Public License v3.0 only](LICENSE)
(`AGPL-3.0-only`). The root license does not replace the terms for upstream or
third-party material.

- **Kernel patches:** The files in [`patches/`](patches/) are for the
  [Asahi Linux kernel](https://github.com/AsahiLinux/linux/blob/asahi-7.2.15-2/COPYING)
  and include material from [Aurora's Linux tree](https://github.com/aurora-silicon/linux).
  The patched kernel stays GPL-2.0-only as a whole. Individual files retain
  their existing SPDX terms, including dual licenses and the Linux syscall
  exception where marked. The patch series is not relicensed to AGPL.
- **Userspace:** See the [userspace license notes](userspace/README.md#license)
  for the standalone loader and the GPL-2.0-only helper, units, and policy
  files. The [GPLv2 text](LICENSES/GPL-2.0-only.txt) is included separately.

## Patches

- `0001`: Runtime trusted-key registration.
- `0002`: Mesa SPI timing and IRQ FIFO support.
- `0003`: T8103 SPI2 and J313 Mesa device tree.
- `0004`: Apple SEP driver, uAPI, diagnostics, and Rust shims.
- `0005`: M1 XART protection and ADT-based OS identity.

## Build

    git clone https://github.com/AsahiLinux/linux.git
    cd linux
    git checkout asahi-7.2.15-2
    git am /path/to/touchid-asahi-m1/patches/000[1-5]-*.patch

Enable `CONFIG_APPLE_SEP=m`, `CONFIG_SPI_APPLE=m`,
`CONFIG_TRUSTED_KEYS=y`, and `CONFIG_RUST_APPLE_RTKIT=y`.

On Fedora Asahi Remix, run `update-m1n1` after installing the DTBs.

Install `/lib/firmware/apple/mesacal-j313.bin` (mode `0600`),
extracted read-only from the machine's own `iBootSystemContainer`
(`nvme0n1p1`).

## XART protection

Patch 0005 keeps `xart_guard=1` enabled on T8103.

SEP provisioning rewrites a shared SKS kind-4 record. Scoped create
and snapshot windows permit rewrites only to its CRC-verified UUID,
while protecting other pre-Linux records, deletions, and level-2
operations. The previous record is backed up to
`/var/lib/aurora-sep-xart-policy-previous.bin`.

KUnit tests cover both authorization paths in
`drivers/soc/apple/xart_guard.rs`.

## OS identity

Stock `m1n1-1.9.9` does not propagate `/chosen/apfs-preboot-uuid`
into the Linux FDT. Patch 0005 reads it from the reserved ADT region
using read-only mapping, falling back to `/chosen/boot-uuid`.
No m1n1 modifications are required.

## Tested

J313 · T8103 · sepOS 13.5 · m1n1-1.9.9 · Fedora 45 · SELinux Enforcing

- SEP initialization, 12 endpoints, and HWRNG registration.
- Fingerprint enrollment, verification, cancellation, and lockout.
- User isolation and PAM fingerprint authentication.
- Suspend/resume and cold-reboot keybag restoration.
- Trusted-key sealing and unsealing.
- XART protection and APFS integrity.

All 8 macOS session records retained their original revisions;
13/13 CRC checks passed. Zero XART refusals and SELinux AVC denials.

**Warning:** Never restore an older `nvme0n1p1` image over newer
anti-replay state.

See `userspace/README.md` for Fedora systemd units and SELinux policy.

## Related

- Packaged installer for Arch Linux ARM: [PlumTouch](https://github.com/B4nJuice/PlumTouch), with lock-screen unlock and a fingerprint window in [WayTouch](https://github.com/B4nJuice/WayTouch).
