# Simple Split Clock

Stacked digital clock widget for KDE Plasma 6 vertical panels.

## Previews

![Simple Split Clock Config](simplesplitclock.png)

![Simple Split Clock on Panel](desktop-2.png)

## Features

- Stacked 24-hour display (hours over minutes)
- Custom font color (with transparency) or Plasma theme color
- Custom font family and size
- Adjustable number spacing (50%–200%)
- Date shown on hover
- Transparent background

## Requirements

- KDE Plasma 6.0+
- Qt6 QML / Plasma Applet API

## Installation

### Git

```bash
mkdir -p ~/.local/share/plasma/plasmoids/
git clone https://github.com/PlasmaDrifter/Widget-simplesplitclock.git ~/.local/share/plasma/plasmoids/local.widget.simplesplitclock
```

### kpackagetool6

```bash
kpackagetool6 -i ~/.local/share/plasma/plasmoids/local.widget.simplesplitclock
```

Right-click your panel or desktop, choose **Add Widgets...**, and search for **Simple Split Clock**.

## Updating

### Git

```bash
cd ~/.local/share/plasma/plasmoids/local.widget.simplesplitclock
git pull
```

### kpackagetool6

```bash
kpackagetool6 -t Plasma/Applet -u local.widget.simplesplitclock.plasmoid
```

Reload Plasma to apply changes:

```bash
systemctl --user restart plasma-plasmashell.service
```

## License

GPLv2 — see [LICENSE](LICENSE).

## Contact

- Reddit: [r/PlasmaDrifterProjects](https://reddit.com/r/PlasmaDrifterProjects)
- Email: [plasmadrifter121@gmail.com](mailto:plasmadrifter121@gmail.com)
