<p align="center"><img src="docs/assets/banner.png" alt="feather-melpa: MELPA fork that builds daily JSON recipe files for feather.el" width="880"></p>

<p align="center"><strong>MELPA fork that builds daily JSON recipe files for feather.el</strong></p>

<p align="center"><a href="https://github.com/conao3/feather-melpa/releases"><img src="https://img.shields.io/github/v/tag/conao3/feather-melpa" alt="Latest tag"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/feather-melpa" alt="License"></a> <a href="https://github.com/conao3/feather-melpa/stargazers"><img src="https://img.shields.io/github/stars/conao3/feather-melpa?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#overview">Overview</a> | <a href="#recipe-format">Recipe Format</a> | <a href="#build-commands">Build Commands</a> | <a href="#api">API</a> | <a href="#license">License</a></p>

<h1>feather-melpa</h1>

A [MELPA](https://github.com/melpa/melpa) fork that generates daily JSON recipe files for [feather.el](https://github.com/conao3/feather.el).

## Overview

This repository tracks the upstream MELPA repository and automatically generates JSON recipe files via Travis CI cron jobs every day. The generated files are available in the `html/` and `html-stable/` directories as `recipes.json`.

## Background

This fork incorporates changes from [PR #5888](https://github.com/melpa/melpa/pull/5888) to support the feather.el package manager.

## About MELPA

MELPA is a growing collection of `package.el`-compatible Emacs Lisp packages built automatically from upstream source code using simple recipes. For more information about MELPA itself, visit [melpa.org](https://melpa.org/).

## Recipe Format

Packages are specified by files in the `recipes` directory using the following format:

```elisp
(<package-name>
 :fetcher [git|github|gitlab|hg|bitbucket]
 [:url "<repo url>"]
 [:repo "user/repo-name"]
 [:commit "commit"]
 [:branch "branch"]
 [:version-regexp "<regexp>"]
 [:files ("<file1>" ...)])
```

### Key Properties

- **`:fetcher`** - Repository type: `git`, `github`, `gitlab`, `hg`, or `bitbucket`
- **`:url`** - Repository URL (required for `git` and `hg` fetchers)
- **`:repo`** - GitHub/GitLab/Bitbucket repository in `user/repo-name` format
- **`:commit`** - Specific commit SHA or ref to checkout
- **`:branch`** - Branch name to use
- **`:version-regexp`** - Regex for extracting version from tags
- **`:files`** - List of files to include in the package

### Example

```elisp
(smex :repo "nonsequitur/smex" :fetcher github)
```

## Build Commands

The `Makefile` provides the following targets:

| Command | Description |
|---------|-------------|
| `make all` | Build all packages and compile index.html |
| `make recipes/<NAME>` | Build a specific recipe |
| `make json` | Build all JSON files |
| `make archive.json` | Generate archive.json with all compiled packages |
| `make recipes.json` | Generate recipes.json with all available packages |
| `make clean` | Clean all generated files |
| `make html` | Build index.html |

## API

The core functionality is in `package-build/package-build.el`, maintained in a [separate repository](https://github.com/melpa/package-build).

### Functions

- `(package-build-all)` - Build packages for all recipes
- `(package-build-archive NAME)` - Build a single package archive

### Variables

- `package-build-working-dir` - Staging directory for repositories
- `package-build-archive-dir` - Output directory for built packages
- `package-build-recipes-dir` - Directory containing recipe files

## License

See [LICENSE](LICENSE) for details.
