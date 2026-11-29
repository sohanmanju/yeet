# yeet

[![Snyk Security](https://snyk.io/test/github/sohanmanju/yeet/badge.svg)](https://snyk.io/test/github/sohanmanju/yeet)
[![Ruff](https://github.com/sohanmanju/yeet/actions/workflows/ci.yml/badge.svg?branch=master&job=lint)](https://github.com/sohanmanju/yeet/actions/workflows/ci.yml)

Yeet is an interactive terminal tool for finding and safely removing files that take up disk space. It scans caches, stale projects, large files, build artifacts, installers, and—on macOS—Xcode data and leftovers from uninstalled apps.

![Yeet scanning system caches](docs/images/system-caches.png)

## Install

On macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/sohanmanju/yeet/master/install.sh | sh
```

On Windows, install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run:

```powershell
uv tool install --python 3.12 https://github.com/sohanmanju/yeet/archive/refs/heads/master.zip
uv tool update-shell
```

The installer sets up uv and Python when needed. To inspect it first, download [install.sh](install.sh) and run `sh install.sh`.

## Use

Start the interactive menu or scan a specific directory:

```sh
yeet ~/Downloads
```

Choose a workflow, review the scan results, select items, and confirm after reviewing their paths and sizes. Workflows include disk exploration, stale projects, large files, system caches, project artifacts, installers, and cleanup history. Xcode cleanup and app leftovers are available on macOS.

To run a workflow directly or export results as JSON:

```sh
yeet --workflow caches
yeet --workflow files --json ~/Downloads
yeet --help
```

## Safe cleanup

Yeet uses Trash when available. Permanent deletion requires confirmation when Trash cannot be used; protected paths remain blocked. Review every selection carefully, especially app leftovers and archives. Yeet runs with your user permissions, so run it as your normal user.

## Configuration

Optional settings live in `~/.config/yeet/config.toml`:

```toml
[deletion]
use_trash = true
confirm_delete = true

[scanner]
days_threshold = 90
large_file_mb = 25

[paths]
protected_paths = ["~/Documents/important"]
ignored_paths = []
```

## Development

Requires [uv](https://docs.astral.sh/uv/getting-started/installation/) and Git.

```sh
git clone https://github.com/sohanmanju/yeet.git
cd yeet
uv sync --extra dev --python 3.12
uv run yeet --help
```

Report issues or contribute at [GitHub](https://github.com/sohanmanju/yeet). See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

[MIT](LICENSE). Built with [Rich](https://github.com/Textualize/rich) and [prompt_toolkit](https://github.com/prompt-toolkit/python-prompt-toolkit).
