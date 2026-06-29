# Changelog

## 1.0.1

### Fixed
- **Agent now loads.** The explicit `"agents": ["./agents/git-push-guard.md"]`
  key in `plugin.json` suppressed agent discovery — `claude plugin details`
  reported `Agents (0)` and `git-push-guard` never registered. Removed the key so
  the agent auto-discovers from the conventional `agents/` directory; details now
  shows `Agents (1) git-push-guard`.
- Added `metadata.description` to `marketplace.json`, clearing the
  `claude plugin validate` warning.

## 1.0.0

- Initial release: `git-push-guard` agent that verifies a push lands under the
  intended GitHub account and strips unintended contributors.
