# touchid-asahi-m1

Touch ID / SEP patches for the 2020 M1 MacBook Air (J313, T8103, sepOS 13.5)
against `AsahiLinux/linux` commit `6ba0637` (`asahi-7.2.15-2`).

Patches 0001, 0002, and 0004 are ported from `aurora-silicon/linux` to Asahi
7.2.15 with unrelated M3/M4/Neo and EL2-sleep changes stripped out. Patch 0003
adds the T8103/J313 SPI2 and Mesa DT nodes. Patch 0005 keeps `xart_guard=1`
enabled on T8103 and reads `/chosen/apfs-preboot-uuid` from the in-memory ADT.

## Patches

- `patches/0001-trusted-keys-runtime-source-registration.patch` - runtime trusted-key source registration for modules
- `patches/0002-spi-apple-mesa-hw-cs-timing-and-irq-fifo.patch` - Mesa-scoped hardware CS setup/hold delays and IRQ FIFO path in `spi-apple.c`
- `patches/0003-arm64-dts-apple-t8103-j313-mesa-spi2.patch` - `t8103.dtsi` `spi2`/`mesa` node (pins 128-130, IRQ 616) and J313 board props (GPIO 108 power, 20 ns CS timing, `apple/mesacal-j313.bin`)
- `patches/0004-soc-apple-sep-driver.patch` - `apple_sep` driver, uAPI, sysfs diag ABI, Mesa binding, and 7.2.15 Rust shims
- `patches/0005-soc-apple-sep-m1-xart-guard-and-adt-identity.patch` - M1 `xart_guard=1` + `COPY_KEYBAG` shared SKS pinning + read-only ADT `apfs-preboot-uuid` fallback

## Applying and building

```sh
git clone https://github.com/AsahiLinux/linux.git
cd linux
git checkout asahi-7.2.15-2
git am /path/to/touchid-asahi-m1/patches/000[1-5]-*.patch
```

Enable `CONFIG_APPLE_SEP=m`, `CONFIG_SPI_APPLE=m`, `CONFIG_TRUSTED_KEYS=y`,
and `CONFIG_RUST_APPLE_RTKIT=y` (selects `CONFIG_RUST_APPLE_MAILBOX`).
On Fedora Asahi Remix, run `update-m1n1` after installing the new DTBs so
Stage 2 `m1n1` picks up `t8103-j313.dtb`.

Per-device calibration (`/lib/firmware/apple/mesacal-j313.bin`, mode 0600) must
be carved read-only from the machine's own `iBootSystemContainer` (`nvme0n1p1`).

## Notes on Patch 0005

### M1 `xart_guard=1`

`aurora-silicon/linux` leaves `T8103.xart_guard = 0` because M1 sepOS 13.5
rewrites a pre-Linux kind-4 record during keybag setup. Tracing `xarm`
(`xarm_trace=1`) on J313 showed:

- Before Linux wrote anything, the 6 MiB `.gl` gigalocker held 11 records:
  8 macOS session records, 2 shared roots (kinds 1 and 2), and 1 shared SKS
  kind-4 record (1654 bytes).
- `provision_identity_keybag()` creates Linux's own kind-4 record (1583 wire
  bytes, tracked in `/var/lib/aurora-sep-xart-owned.bin`) and rewrites that
  single shared SKS record (to 1812 wire bytes) during both `CREATE_KEYBAG`
  and the immediate `COPY_KEYBAG`.
- Subsequent `resnapshot_identity_keybag()` calls (`ENROL`, `VERIFY`, `DELETE`)
  rewrite Linux's record (1583 bytes) and that same shared SKS record (1812 bytes).

Patch 0005 keeps `xart_guard=1` on `T8103` by holding `keybag_create_window`
across `CREATE_KEYBAG` + `COPY_KEYBAG` (backing up the prior record with an
`AXGP` CRC32 header to `/var/lib/aurora-sep-xart-policy-previous.bin`) and
wrapping `resnapshot_identity_keybag()`'s `COPY_KEYBAG` in
`keybag_snapshot_window()`, which allows rewrites (never deletes, never at
level 2, never any other pre-Linux record) only to that CRC-verified UUID.

Unit tests for both windows live directly in `drivers/soc/apple/xart_guard.rs`
under `#[kunit_tests(apple_sep_xart_guard)]`.

### Stock `m1n1` OS identity

Stock `m1n1-1.9.9` leaves iBoot's ADT in `/reserved-memory` (`label = "adt"`)
without copying `/chosen/apfs-preboot-uuid` into the Linux FDT. When FDT
`/chosen/apfs-preboot-uuid` is absent, `adt_shim.c` + `adt.rs` maps that region
read-only (`memremap(..., MEMREMAP_WB)`) and extracts `/chosen/apfs-preboot-uuid`
(falling back to `/chosen/boot-uuid`), so `diag/os_identity` resolves to `chosen`
without modifying Stage 1 or Stage 2 `m1n1`.

## Tested hardware state (J313, sepOS 13.5, stock `m1n1-1.9.9`, Fedora 45 SELinux Enforcing)

- SEP cold boot (~840 ms attach, 12 endpoints ready in ~3.5 s, `os_identity=chosen`, `hwrng=registered`).
- `fprintd-enroll`, `fprintd-verify` (match, `TemplatesUpdated`, no-match lockout tracking, cross-user rejection), cancel/timeout recovery, `systemctl suspend`/resume (`sleeps=1`), cold-reboot restore (`restore=restored`), `keyctl` trusted key seal/unseal, and `pam_fprintd` + `aurora-touchid-rearm` password re-arm with `xart_guard_refusals=0` and 0 SELinux AVC denials.
- Post-test APFS inspection of `/dev/nvme0n1p1` confirmed all 8 macOS session records kept their pre-Linux revisions (13/13 CRC-valid, 0 malformed). Note: never restore an older raw image of `nvme0n1p1` over a newer anti-replay state.

See `userspace/README.md` for the Fedora systemd loader units and SELinux policy.
