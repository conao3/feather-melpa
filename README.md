<p align="center"><img src="docs/assets/banner.png" alt="feather-melpa: MELPA fork that builds daily JSON recipe files for feather.el" width="880"></p>

<p align="center"><strong>MELPA fork that builds daily JSON recipe files for feather.el</strong></p>

<p align="center"><a href="https://github.com/conao3/feather-melpa/releases"><img src="https://img.shields.io/github/v/tag/conao3/feather-melpa" alt="Latest tag"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/feather-melpa" alt="License"></a> <a href="https://github.com/conao3/feather-melpa/stargazers"><img src="https://img.shields.io/github/stars/conao3/feather-melpa?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#build-commands">Build Commands</a> | <a href="#repository-layout">Repository Layout</a> | <a href="#license">License</a></p>

Package clients such as `feather.el` need machine-readable JSON recipe indexes alongside standard MELPA archives so they can resolve package metadata without evaluating raw Elisp recipes. `feather-melpa` tracks upstream MELPA (incorporating upstream PR #5888) and generates daily `recipes.json` and `archive.json` files under `html/` and `html-stable/`.

## Quick Start

This repository is a MELPA build tree and JSON feed generator used by `feather.el` and archive builders. Clone the repository and build the JSON files directly:

```sh
git clone https://github.com/conao3/feather-melpa.git
cd feather-melpa
make json
```

Prebuilt recipe indexes live at `html/recipes.json` (rolling) and `html-stable/recipes.json` (stable).

## Build Commands

| Command | Output |
| --- | --- |
| `make all` | Builds `packages`, `packages/archive-contents`, `json`, and `index`. |
| `make json` | Builds both `html/archive.json` and `html/recipes.json`. |
| `make html/archive.json` | Generates the rolling package archive JSON metadata. |
| `make html/recipes.json` | Generates the rolling recipe index JSON. |
| `make html-stable/recipes.json` | Generates the stable recipe index JSON. |

## Repository Layout

- `recipes/`: 4,320 MELPA package recipe files.
- `package-build/`: Vendored `package-build` subtree used to compile packages and emit metadata.
- `html/` and `html-stable/`: Generated site assets plus `recipes.json` and `archive.json`.
- `docker/`: Container definitions for `builder`, `logprocessor`, `nginx`, `rsyncd`, and `syncer`.
- `scripts/`: Maintenance utilities (`expired`, `missing`).
- `.travis.yml`: Travis CI configuration for recipe validation.

## License

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
