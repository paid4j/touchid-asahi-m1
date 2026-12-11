# Fedora systemd + SELinux glue

`apple_sep` does not export an OF modalias because `/var/lib` and
`/dev/disk/by-partlabel/iBootSystemContainer` must exist before probe.

- `systemd/aurora-sep.service`, `systemd/aurora-sep-load`: loads `apple_sep`
  once `/var/lib` and `iBootSystemContainer` are mounted (skips if the module
  is absent or `apple_sep.disable` is on the kernel cmdline).
- `systemd/aurora-sep-ready.service`, `systemd/aurora-sep-ready`: opens
  `/dev/sep-bio` before `fprintd.service` so Catacomb restore finishes before
  the first prompt.
- `selinux/aurora_sep.te`, `selinux/aurora_sep.fc`: SELinux Enforcing policy
  for `/dev/sep-bio`, `/dev/sep-bio-rearm`, `/var/lib/aurora-sep-*.bin`,
  `/var/lib/apple-sep-catacomb-*.bin`, `/run/aurora-touchid-rearm.sock`, and
  `/usr/local/s?bin/aurora-sep-load`.

Pair with `libfprint` (`aurora` driver), `fprintd`, and `aurora-touchid-rearm`
from `aurora-silicon/aurora-sep-userspace`, keeping `pam_unix.so` enabled as
fallback in PAM.

## License

- `systemd/aurora-sep-load` is the standalone loader for this port and is
  licensed under [AGPL-3.0-only](../LICENSE).
- `systemd/aurora-sep-ready`, both systemd service units, and
  `selinux/aurora_sep.te` and `selinux/aurora_sep.fc` are
  [GPL-2.0-only](../LICENSES/GPL-2.0-only.txt). The service units and policy
  files adapt [Aurora's SEP tooling](https://github.com/aurora-silicon/linux/tree/41a02cefcf581d3905149bd012353d73ee69fc12/tools/aurora-sep),
  which is also shipped in the [GPL-2.0-only Fedora Aurora package](https://github.com/aurora-silicon/fedora-aurora/blob/0d646d0ad4e3452f6193b07dbd08a7cf5fc7a9a7/packages/aurora-sep/aurora-sep.spec).
