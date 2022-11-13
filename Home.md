### TODO

- [x] Simplify array expansions (fixed in Bash 4.4)
- [x] Consider using pipes instead of temporary files
- [x] Use `getopts` for argument parsing
- [ ] ~~Avoid creating backup if the new image is the same as the current one~~
  - PE signature differs every time, trivial comparison with `cmp` does not work
- [x] Support multiple initramfs per kernel?
  - [ ] Review initrd list vs sourcing mkinitcpio presets
- [ ] Consider supporting `kernel-install(8)`
  * ~~What to do with the default `90-loaderentry.install`?~~ Fixed in newer systemd (exit code 77)
  * Use `/etc/kernel/cmdline` in this mode
  * The hook part can be moved to [pacman-kernel-install-git](https://aur.archlinux.org/packages/pacman-kernel-install-git/) or similar
  * What to do with image rebuild on microcode update?
- [x] Move `/etc/default/sbupdate` to `/etc/sbupdate.conf`?
- [x] Move default key directory to `/etc`
- [x] Generalize initrd prepend mechanism
- [x] Recognize `DB.key` and `db.key` automatically using `extglob`. Consider removing `KEYFILE` and `CRTFILE` options for less clutter.
- [ ] Add tests (how?)
  - QEMU + OVMF
- [x] Add continuous integration
- [x] Warn if running from hook and an unsigned extra file is found
- [ ] Investigate TPM to store the platform key securely
  - https://github.com/tpm2-software/tpm2-tss-engine
- [x] Use GitHub Actions
- [ ] `systemd-measure` support
- [ ] [systemd/systemd@6e50cf3](https://github.com/systemd/systemd/commit/6e50cf38a6196af0d46b274c29125b6e58d310bb)