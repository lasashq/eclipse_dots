# Eclipse dotfiles

These dotfiles configure the [Umbriel](https://github.com/noctalia-dev/umbriel)
Wayland compositor and the [Noctalia](https://github.com/noctalia-dev/noctalia)
desktop shell. GNU Stow manages the symlinks; the files in `homedir/` mirror
paths under your home directory.

## Install packages

Start from an up-to-date Arch Linux installation with working graphics drivers
and `sudo` access. Update the system and install the core packages:

```sh
sudo pacman -Syu --needed git stow umbriel noctalia polkit ddcutil noto-fonts
```

- `umbriel` and `noctalia` are available in Arch's official repositories.
- `ddcutil` is used by the configured DDC/CI brightness controls. Its operation
  depends on monitor support and device permissions.
- `noto-fonts` provides a general-purpose fallback font.

For the configured audio, network, Bluetooth, and battery widgets, install
these packages if their functionality is not already provided by your system:

```sh
sudo pacman -S --needed pipewire pipewire-pulse wireplumber networkmanager bluez bluez-utils upower
```

Do not enable these services blindly if you already use alternatives. If you
use NetworkManager and BlueZ, enable their system services:

```sh
sudo systemctl enable --now NetworkManager.service
sudo systemctl enable --now bluetooth.service
```

PipeWire user services are started through the systemd user session. UPower is
typically activated over D-Bus. The keyboard widget requests the
**CaskaydiaCove NF** font; install that Nerd Font separately if you want the
configured glyphs to render as intended.

## Clone the repository

Clone this repository and change into its directory:

```sh
git clone https://github.com/lasashq/eclipse_dots.git dotfiles
cd dotfiles
```

## Back up conflicting files

Stow will not overwrite existing files at paths it needs to link. Back up or
move any existing Umbriel or Noctalia configuration and the icon file first:

```sh
mkdir -p ~/.config-backup
for path in umbriel noctalia; do
  if [ -e "$HOME/.config/$path" ]; then
    mv "$HOME/.config/$path" "$HOME/.config-backup/$path"
  fi
done
if [ -e "$HOME/.icons/cachyos.svg" ]; then
  mkdir -p ~/.icons-backup
  mv "$HOME/.icons/cachyos.svg" ~/.icons-backup/
fi
```

## Link the dotfiles with GNU Stow

From the repository root, preview the links and then apply them:

```sh
stow --simulate --verbose --target="$HOME" homedir
stow --verbose --target="$HOME" homedir
```

The `homedir` package links `.config/umbriel`, `.config/noctalia`, and
`.icons/cachyos.svg` into your home directory. Do not run Stow with `sudo`.
To remove these links later, run this from the repository root:

```sh
stow --delete --target="$HOME" homedir
```

## Review machine-specific settings

Before starting the session, check the following settings and adjust them for
your hardware and preferences:

- `homedir/.config/umbriel/io.toml` specifies monitor names, resolutions,
  positions, keyboard layout, and touchpad behavior.
- `homedir/.config/noctalia/theme-wallpaper.toml` points to
  `~/Pictures/walls-catppuccin-mocha`; create that directory (from [there](https://github.com/orangci/walls-catppuccin-mocha)) or change the path
  to your wallpaper collection.
- `homedir/.config/noctalia/system.toml` sets the location to Amsterdam.
- `homedir/.config/noctalia/widgets/bar-widgets.toml` requests the
  CaskaydiaCove Nerd Font family.

Log in to the **Umbriel** session from your display manager, or start it using
the method supported by your login setup. Umbriel's configuration autostarts
Noctalia.

## Updating

Pull the latest repository changes and re-run Stow from its root:

```sh
git pull
stow --restow --target="$HOME" homedir
```
