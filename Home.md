### TODO

- [x] Simplify array expansions (fixed in Bash 4.4)
- [ ] Consider using pipes instead of temporary files
- [ ] Use `getopt(1)` for argument parsing
- [ ] Avoid creating backup if the new image is the same as the current one
- [x] Support multiple initramfs per kernel?
  - Needs improvements
  - Review initrd list vs sourcing mkinitcpio presets
- [ ] Consider supporting `kernel-install(8)`
  * ~~What to do with the default `90-loaderentry.install`?~~ Fixed in newer systemd (exit code 77)
  * Use `/etc/kernel/cmdline` in this mode
  * The hook part can be moved to [pacman-kernel-install-git](https://aur.archlinux.org/packages/pacman-kernel-install-git/) or similar
  * What to do with image rebuild on microcode update?
- [ ] Move `/etc/default/sbupdate` to `/etc/sbupdate.conf`?
- [ ] Move default key directory to `/etc`
- [ ] Generalize initrd prepend mechanism
- [ ] Recognize `DB.key` and `db.key` automatically using `extglob`. Consider removing `KEYFILE` and `CRTFILE` options for less clutter.
- [ ] Add tests (how?)
  - QEMU + OVMF
- [x] Add continuous integration
- [ ] Warn if running from hook and an unsigned extra file is found
