## Summary

Add a focused pull request template so contributions to Glimmer consistently explain the change, verification, and user-facing impact.

## Why

Glimmer is an Android app with overlay and optional system integrations. Changes can affect permissions, privacy, battery use, and device compatibility, so reviewers need those impacts called out explicitly.

## Checklist

- [ ] I read the contribution guidelines.
- [ ] The PR is focused and linked to a relevant issue when applicable.
- [ ] I tested the change, or explained why testing was not possible.
- [ ] I documented behavior or setup changes.
- [ ] I considered Android version compatibility and lifecycle behavior.
- [ ] I considered battery, memory, and performance impact.
- [ ] I considered privacy, data collection, and permission impact.
- [ ] I did not add secrets, API keys, or personal data.

## Change type

- [ ] Bug fix
- [ ] Feature
- [ ] Documentation
- [ ] Refactor
- [ ] Build / tooling

## Testing

Describe the commands, device, emulator, or manual steps used to verify this change.

## Screenshots or recordings

Add them when the change affects the UI.