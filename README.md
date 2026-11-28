# grub-mono-minimal

Minimalist full-screen black-and-white GRUB2 boot theme designed for Fedora + Windows dual-boot systems.

![Mono Minimal GRUB2 Theme Preview](preview.png)

## Highlights

- **Full-screen minimalist layout** — pure `#000000` background with clean 48px outer margins, full-width header, uniform 1px hairline divider, and left-aligned bottom key hints.
- **All boot entries visible** — full-height boot menu (`height = 100%-196`) displays all installed kernels, rescue entries, Windows Boot Manager, and UEFI Firmware Settings at once without scrolling or truncating long kernel strings.
- **Seconds-only countdown** — clean `AUTO-BOOT IN %ds` timer aligned to the top-right header with no progress bar clutter.
- **High-contrast monochrome styling** — inverted solid `#FFFFFF` active selection bar with `#000000` text, crisp Geist / Geist Mono `.pf2` typography, and uniform monochrome rounded-square OS icon badges (`fedora`, `windows`, `efi`, `gnu-linux`, `restart`, `shutdown`).
- **Matching console & edit view** — styled `terminal-box` and `Geist Mono` terminal font for GRUB edit (`E`) and console (`C`) screens.

## Install

```bash
git clone git@github.com:faridfirdaus-fred/grub-mono-minimal.git
cd grub-mono-minimal
sudo ./install.sh
```

`install.sh`:
1. Copies `mono-minimal/` into `/boot/grub2/themes/mono-minimal` and restores SELinux labels (`restorecon`) when available.
2. Saves both a timestamped backup and a `.mono-minimal.orig` baseline of `/etc/default/grub`.
3. Enables `GRUB_TERMINAL_OUTPUT="gfxterm"`, `GRUB_GFXMODE="1920x1080,auto"`, `GRUB_GFXPAYLOAD_LINUX="keep"`, and `GRUB_THEME="/boot/grub2/themes/mono-minimal/theme.txt"`.
4. Regenerates `/boot/grub2/grub.cfg` via `grub2-mkconfig`.

## Uninstall

```bash
sudo ./uninstall.sh
```

Removes `/boot/grub2/themes/mono-minimal`, restores the original `/etc/default/grub` backup, and regenerates `/boot/grub2/grub.cfg`.

## Rebuild Theme Assets

Prebuilt `.pf2` fonts, 9-slice UI assets, icons, and `theme.txt` are already included under `mono-minimal/`. To customize and regenerate them (plus `preview.png`):

```bash
python3 build_theme.py
```

Requires Python 3 with Pillow (`python3-pillow`), `grub2-mkfont`, and Geist fonts (`/usr/share/fonts/vercel-geist-fonts` and `/usr/share/fonts/vercel-geist-mono-fonts`).

## License

[MIT](LICENSE)
