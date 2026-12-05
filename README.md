# LegionAura

A Linux RGB keyboard controller for supported Lenovo Legion, LOQ and IdeaPad Gaming laptops.

LegionAura lets you control your keyboard lighting through a CLI or GUI, with support for four-zone colours, lighting effects and screen-based lighting.

## Features

- **Four-zone RGB:** Set individual colours for each keyboard zone.
- **Lighting effects:** Static, Breath, Wave, Hue and Off.
- **Screen Sync:** Match keyboard lighting to the colours on your screen.
- **Wallpaper Accent:** Set keyboard lighting using your wallpaper's colours.
- **CLI and GUI:** Control lighting from the terminal or a graphical interface.
- **Brightness control:** Adjust keyboard brightness.

## Compatibility

LegionAura requires a compatible Lenovo laptop with a **4-zone RGB keyboard**.

It does not support single-colour backlighting, white backlighting, 1-zone, 3-zone or per-key RGB keyboards. Compatibility depends on the keyboard hardware, not just the laptop model.

## Installation

### Arch Linux

```bash
yay -S legionaura
```

### Build from source

Dependencies: a C++17 compiler, CMake, pkg-config, libusb-1.0, and Qt 6.5 or newer (Widgets and Multimedia). Screen Sync uses `QScreenCapture`, which Qt 6.4 does not have.

On Debian, Ubuntu, and Linux Mint:

```bash
sudo apt install build-essential cmake pkg-config libusb-1.0-dev libgl1-mesa-dev libglu1-mesa-dev
```

Ubuntu 24.04 and Linux Mint 22 package Qt 6.4.2, which is too old. Install a Qt 6.5 or newer `gcc_64` build (Qt Online Installer or [aqtinstall](https://github.com/miurahr/aqtinstall)), then point CMake at it:

```bash
git clone https://github.com/Nivedck/LegionAura.git
cd LegionAura

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH="$HOME/Qt/6.5.3/gcc_64"
cmake --build build -j"$(nproc)"
```

That official 6.5 Linux build is linked against ICU 56 (`libicuuc.so.56`, `libicui18n.so.56`, `libicudata.so.56`). Current Ubuntu and Mint releases ship ICU 74, and linking then fails with `undefined reference to ucal_get_56`. Qt looks for those libraries in its own `lib` directory. They come from Fedora 24's `libicu-56.1-4.fc24.x86_64` package. CMake reports this at configure time when the libraries are missing. `libgl1-mesa-dev` is required as well: that Qt build looks for OpenGL headers on the system.

If the distribution already ships Qt 6.5 or newer, the prefix is unnecessary:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

The binaries are `build/gui/legionaura-gui` and `build/cli/legionaura` until you install them.

The internal keyboard is root-only until the udev rule is installed. `cmake --install` installs it. To use the build tree without a full install:

```bash
sudo cp udev/60-legionaura.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

`udevadm trigger` applies the rule to the internal keyboard. Nothing has to be unplugged.

## Usage

Start the graphical interface:

```bash
legionaura-gui
```

Or use the command-line interface:

```bash
legionaura --help
```

`~/.config/legionaura/config.json` is written only after the keyboard accepts a command. `legionaura apply` restores that file. Running under `sudo` still saves it in the invoking user's home directory.

## Notes

- Screen Sync requires the GUI to remain open. On Wayland, screen capture uses PipeWire and the desktop portal.
- Wallpaper Accent is currently in beta.
- USB access is handled through the installed udev rules.

## Contributing

Contributions, bug reports and suggestions are welcome. Feel free to open an issue or submit a pull request.

## License

[MIT License](LICENSE)