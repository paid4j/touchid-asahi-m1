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
