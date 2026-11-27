touchid-asahi-m1

Touch ID / Secure Enclave (SEP) patches for the 2020 M1 MacBook Air (J313, T8103, sepOS 13.5), based on AsahiLinux/linux commit 6ba0637 (asahi-7.2.15-2).

Patches 0001, 0002, and 0004 port SEP support from aurora-silicon/linux. Patch 0003 adds J313 Mesa/SPI2 device-tree support. Patch 0005 enables M1 XART protection and ADT-based OS identity detection.

Patches
0001: Runtime trusted-key source registration.
0002: Mesa SPI hardware CS timing and IRQ FIFO support.
0003: T8103 SPI2/Mesa and J313 device-tree nodes.
0004: Apple SEP driver, uAPI, diagnostics, and Rust compatibility shims.
0005: T8103 XART guard and ADT OS identity fallback.
Build
sh
git clone https://github.com/AsahiLinux/linux.git
cd linux
git checkout asahi-7.2.15-2
git am /path/to/touchid-asahi-m1/patches/000[1-5]-*.patch


Enable:

CONFIG_APPLE_SEP=m
CONFIG_SPI_APPLE=m
CONFIG_TRUSTED_KEYS=y
CONFIG_RUST_APPLE_RTKIT=y

On Fedora Asahi Remix, run update-m1n1 after installing the DTBs.

The device-specific calibration file, /lib/firmware/apple/mesacal-j313.bin (mode 0600), must be extracted read-only from the machine's own iBootSystemContainer (nvme0n1p1).

XART protection

Patch 0005 keeps xart_guard=1 enabled on T8103.

SEP keybag provisioning rewrites a pre-existing shared SKS kind-4 record during CREATE_KEYBAG and COPY_KEYBAG. The patch narrowly permits this through CRC-verified UUID ownership and scoped create/snapshot windows.

It backs up the original record to /var/lib/aurora-sep-xart-policy-previous.bin and tracks Linux-owned records separately. Rewrites are restricted to the authorized UUID; deletions, level-2 operations, and other pre-Linux records remain protected.

KUnit tests cover both authorization windows in drivers/soc/apple/xart_guard.rs.

OS identity

Stock m1n1-1.9.9 does not copy iBoot's /chosen/apfs-preboot-uuid into the Linux FDT. When absent, the SEP driver reads it from the reserved ADT region using read-only mapping, falling back to /chosen/boot-uuid.

This avoids modifying either m1n1 boot stage.

Tested

Hardware: J313, T8103, sepOS 13.5, stock m1n1-1.9.9
Software: Fedora 45 Asahi Remix, SELinux Enforcing

Verified:

SEP initialization, 12 endpoints, and HWRNG registration.
Fingerprint enrollment, verification, lockout tracking, and user isolation.
Cancellation, timeout recovery, and suspend/resume.
Cold-reboot keybag restoration.
Trusted-key sealing and unsealing.
PAM fingerprint authentication and password re-arm.
XART protection with zero refusals.
Zero SELinux AVC denials.
APFS integrity: all 8 macOS session records retained their original revisions; 13/13 CRC checks passed.

Warning: Never restore an older raw image of nvme0n1p1 over newer anti-replay state.

See userspace/README.md for Fedora systemd units and SELinux policy.
