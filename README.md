# ErgenOS Welcome

<p align="center">
  <img src="data/io.github.ergenossw.ergenoswelcome.png" alt="ErgenOS logo" width="220">
</p>

[![Tests](https://github.com/ErgenosSW/ErgenOS-Welcome/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/ErgenosSW/ErgenOS-Welcome/actions/workflows/tests.yml)
[![Version](https://img.shields.io/badge/version-1.0.3-orange)](https://github.com/ErgenosSW/ErgenOS-Welcome/tree/v1.0.3)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)](LICENSE)

ErgenOS Welcome is the welcome application included with [ErgenOS](https://github.com/ErgenosSW/ErgenOS-Linux).

It opens the installer in the live environment and provides quick access to ErgenPac, ErgenCTL, the official ErgenOS website, ErgenOS Wiki and project resources. Online links follow the desktop language (English or Polish). Automatic startup can be disabled from the application.

## Version 1.0.3 in ErgenOS 1.3.1

ErgenOS 1.3.1 includes Welcome 1.0.3. See [CHANGELOG.md](CHANGELOG.md).

## Development

Run from the source tree:

```bash
PYTHONPATH=src python3 -m ergenos_welcome.app
```

Run the test suite:

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

Build with Meson:

```bash
meson setup build
meson compile -C build
```

## License

ErgenOS Welcome is available under the [GPL-3.0-or-later](LICENSE) license.
