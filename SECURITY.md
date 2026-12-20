# Security Policy

Chimp listens for MIDI events, talks to PipeWire/D-Bus/OBS, and can execute user-configured desktop commands via `chimpd`.

## Supported Versions

The latest release on `main`. Fixes ship in a new release and are not backported.

## Reporting a Vulnerability

Please **do not** open a public issue with exploit details. Report vulnerabilities privately via GitHub Security Advisories:

- [Report a vulnerability](https://github.com/shanefagan/chimp/security/advisories/new) (**Security** tab → **Report a vulnerability**)

Include the version (`chimp --version` / `chimpd --version`), distro and Plasma/Qt version, affected component, and reproduction steps. Expect an initial response within a week.

## Scope

In scope:
- Command injection or unintended execution outside a user's explicitly configured commands in `chimpd`
- Unsafe YAML/kit/profile parsing when importing untrusted files
- D-Bus, WebSocket (OBS), or packaging privilege-escalation issues

Out of scope (by design):
- A user intentionally configuring `chimpd` to run a shell command when pressing a pad
