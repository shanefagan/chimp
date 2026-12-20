## Summary

<!-- Briefly describe what this PR changes and why. -->

## Verification Checklist

- [ ] `just fmt && just check` passes (`ruff`, `bandit`, `pytest`, `chimp --check-install`)
- [ ] If changing hardware, PipeWire, OBS, or Plasma behavior: tested with `just live` (or noted what could not be tested)
- [ ] If changing MIDI controller mappings or YAML definitions: validated against the affected controller(s)
- [ ] If bumping the version: used `just bump <version> "<summary>"`
