# Festnetz-Check for Arch Linux

This repository contains an Arch Linux `PKGBUILD` for **Festnetz-Check**, a broadband measurement application developed for the German Bundesnetzagentur.

The Festnetz-Check allows you to measure the actual data transfer rate of your broadband connection. For more information, please visit [breitbandmessung.de](https://breitbandmessung.de).

This package uses the official Linux Debian package from breitbandmessung.de and is based upon the package [arch-breitbandmessung-bin](https://github.com/s-mod/arch-breitbandmessung-bin).

## Requirements

- `base-devel` for base development tools
- `asar` as a build dependency
- `net-tools` as a runtime dependency

## Build and install

Change into the directory containing the `PKGBUILD` and run:

```bash
makepkg -cCsi
```

This builds the package, installs missing dependencies where possible, and installs the resulting package with `pacman`.

To build the package without installing it:

```bash
makepkg -cC
```

The resulting package can then be installed manually:

```bash
sudo pacman -U festnetz-check-bin-*.pkg.tar.zst
```

## Updating the package

When updating the `PKGBUILD`:

1. Update `pkgver` for a new application release.
2. Update the source checksums in `sha256sums`.
3. Set `pkgrel` to `1` for a new upstream version, or increment it for packaging-only changes.
4. Update SRCINFO file:

   ```bash
   makepkg --printsrcinfo > .SRCINFO
   ```
   
5. Rebuild and reinstall:

   ```bash
   makepkg -cCsi
   ```

## Removal

```bash
sudo pacman -R festnetz-check-bin
```

## License

This repository provides Arch Linux packaging instructions; the application itself is downloaded from the official website. Some source code for the Desktop client can be found in the [official Git Repository](https://github.com/Breitbandmessung/ias-desktop). Refer to the included `LICENSE` file and the apps’s terms for usage and redistribution.
