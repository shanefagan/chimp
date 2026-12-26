# AGENTS.md — Developer & Coding Agent Guide for Chimp

Chimp is a **Python 3.12+ / PySide6 + Kirigami** desktop app and daemon (`chimpd`) that turns MIDI controllers (Akai LPD8 mk2, KO II, MicroFreak, and other YAML-defined controllers) into a KDE Plasma control deck, plus **Chimp Loop** (`chimp-loop`). It targets **Arch / CachyOS** first and ships Debian (13+) and Fedora packages.

## Directory Layout

- `chimp/app.py`, `chimp/backend.py`, `chimp/device.py`, `chimp/protocol.py` — LPD8 mk2 editor and MIDI/SysEx protocol handling.
- `chimp/controllers/` — Built-in YAML controller profiles (`akai-*.yaml`, `korg-*.yaml`, `arturia-*.yaml`, `behringer-*.yaml`, `novation-*.yaml`, `teenage-engineering-*.yaml`).
- `chimp/desktop/` — `chimpd` background service: actions, PipeWire/Pulse audio, focus tracking (`focus.py`, including `bpfrag`'s read-only system-bus interface `com.performativenonsense.Bpfrag1`), OBS, overlay, soundboard, tray, systemd user unit management.
- `chimp/loop/` — Chimp Loop drum/kit audio engine, mixer, DSP, FX, synth, gamepad/controller mapping.
- `chimp/qml/` — Kirigami / QtQuick UI files.
- `chimp/selfcheck.py` — `--check-install`: verifies module imports and QML compilation offscreen.
- `packaging/` — Arch (`arch/PKGBUILD`), Debian (`debian/`), Fedora (`rpm/chimp.spec`), `.desktop` files, `chimp.service`, man pages, `bump-version.sh`.
- `tests/` — Offline `pytest` suite plus interactive/hardware scripts (`live_check.py`, `live_desktop_actions.py`, `mic_mute_probe.py`, `bench_knob.py`).

## Verification Commands

CI runs the same `justfile` recipes:

```bash
just dev            # uv venv on top of system PySide6/Kirigami/python-rtmidi + dev group
just fmt            # ruff check --fix . && ruff format .
just check          # lint (ruff check + format --check), security (bandit), test (QT_QPA_PLATFORM=offscreen pytest), check-install
just bump <ver> "<note>"  # update pyproject.toml, packaging metadata, and man pages in sync
just sign v<ver>    # sign and publish a release that CI drafted: the maintainer's key, so only if he asks
just clean          # remove build output
```

Package recipes (`just deb`, `just rpm`, `just arch`, plus `*-lint` and `*-smoke`) run in Debian 13, Fedora, and Arch containers in CI.

## Critical Invariants

1. **System PySide6 and Kirigami**: Never pin PySide6 or Kirigami from PyPI as runtime dependencies — Kirigami QML plugins are built against system Qt.
2. **Distro dependency floors**: `hatchling`, `python-rtmidi`, and `numpy` floors follow the oldest supported distro (Debian 13) and are intentionally ignored in `.github/dependabot.yml`. Fedora bundles `python-rtmidi` into `/usr/lib64/chimp/python` in `packaging/rpm/chimp.spec`.
3. **Keep `bpfrag` integration read-only**: `chimp/desktop/focus.py` consumes `com.performativenonsense.Bpfrag1` (`/com/performativenonsense/Bpfrag1`, `StateChanged`, `GamePid`, `Game`, `State`) and falls back gracefully when `bpfrag` isn't running.
4. **Offline checks stay headless**: Unit tests and `--check-install` run with `QT_QPA_PLATFORM=offscreen` and must not require real MIDI hardware or a live Plasma session.
5. **Safe subprocess invocation**: Invoke system tools (`wpctl`, `busctl`, etc.) with argument lists (`shell=False`); user-configured commands are deliberate user actions.
6. **Version parity**: Always use `just bump <version> "<note>"` so `pyproject.toml`, `PKGBUILD`, `chimp.spec`, `debian/changelog`, and man pages stay in sync.
