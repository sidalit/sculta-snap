<div align="center">

# Sculta

**Scriptable 3D modeling and rendering for developers and AI agents.**

[![sculta](https://snapcraft.io/sculta/badge.svg)](https://snapcraft.io/sculta)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Sculta](https://github.com/wrong-nebula/sculta), a headless 3D modeling engine.

</div>

---

## Getting Started

<a href="https://snapcraft.io/sculta"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install sculta --beta
sculta --help
sculta eval --out part.stl model.sculta
```

To connect a compatible client, configure `sculta.mcp` as its stdio MCP command.
The v0.4.6 binaries may identify themselves as Forma in help output or MCP metadata.

## Configure

There are no `snap set` options.

## Limitations

- Use visible folders in your home directory for scripts and exports. For mounted removable storage, run `sudo snap connect sculta:removable-media`.
- Blender's `.blend` export requires the upstream Blender bridge, which is unavailable in the snap.

## Build

```bash
git clone https://github.com/sidalit/sculta-snap.git
cd sculta-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/sculta-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/wrong-nebula/sculta/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/sculta-snap/blob/main/LICENSE).
