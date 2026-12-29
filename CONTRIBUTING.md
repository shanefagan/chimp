# Contributing to Chimp

Thanks for contributing! Chimp uses system **PySide6**, **Kirigami**, and **python-rtmidi** with a local `uv` virtualenv for dev tools (`ruff`, `bandit`, `pytest`).

## Development Setup

```bash
just dev          # creates .venv on top of system packages and installs dev tools
just run          # launch the editor from source
just service      # launch chimpd from source
```

## Checks Before Submitting a PR

```bash
just fmt          # ruff check --fix . && ruff format .
just check        # ruff lint/format, bandit, offscreen pytest, and chimp --check-install
```

CI runs these same recipes on Debian 13 and builds/smoke-tests the `.deb`, `.rpm`, and Arch packages.

If your change affects hardware MIDI I/O, PipeWire, OBS, or Plasma desktop actions, test with `just live` (or clearly note what you could not test on real hardware).

## Adding Controller Profiles

Controller YAML definitions live in `chimp/controllers/`. Keep filenames consistent (`<vendor>-<model>.yaml`) and include tests where appropriate.

## Releases

Versions are updated across `pyproject.toml`, packaging files, and man pages with:

```bash
just bump <version> "<summary>"
```

The maintainer then commits, pushes, and runs `just release v<version>`. That runs [tagalong](https://github.com/shanefagan/tagalong) on the maintainer's computer: it asks for the release notes, waits until CI passed, and pushes the signed tag. CI builds the packages, records which commit they were built from, and leaves a draft of the release. tagalong checks each file in the draft against that record and the tag, adds a signed list of their checksums, and publishes the release. The key stays out of every workflow, where whoever got into the GitHub account could use it.

## License

By contributing, you agree that your contributions are licensed under the **MIT License**.
