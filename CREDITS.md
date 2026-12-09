# CaramOS branch

This is CaramOS's copy of [vinceliuice/MacTahoe-icon-theme](https://github.com/vinceliuice/MacTahoe-icon-theme)
(GPL-3.0, see COPYING), used by [caramos-looks](https://github.com/VN-Linux-Family/caramos-looks) for its
macOS-style look. Branch `caramos` started from upstream `main` at 839848b.

Changes on this branch:

- Apple and Windows logos removed: `start-here*`, `distributor-logo-windows`, `safari`, `Appstore`, and every
  drawing with the Apple glyph. The Start button and the distributor logo come from the inherited theme, which
  draws the CaramOS logo.
- The Finder face (`file-manager.svg`) is the pack's own folder icon; the App Store icon is removed.
- The Templates folder, which carried the Applications "A", is the plain folder.
- The Apple logo inside `gnome-disks.svg` is removed.

These changes are made by `tools/strip_logos.py` in caramos-looks. After merging from upstream, run
`strip_logos.py <this checkout> --apply` again; without `--apply` it lists anything left and exits 1.

All credit for the icons goes to vinceliuice and the MacTahoe contributors.

---

Bản này là bản sao của CaramOS từ bộ icon MacTahoe của vinceliuice (GPL-3.0). Nhánh `caramos` gỡ logo Apple và
Windows, icon Finder và App Store, để CaramOS dùng cho kiểu giao diện giống macOS.
