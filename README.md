# Digital Product Ops Marketplace Pilot

This public test catalog contains one synthetic plugin. Use a separate pilot marketplace with opt-in access. Keep the production catalog and its settings unchanged.

## Plugins

| Plugin | Description |
| --- | --- |
| `pilot-check` | Returns a fixed verification phrase for a marketplace installation test. |

## Test the migration

| Stage | Plugin manifest | Version |
| --- | --- | --- |
| Baseline, initially on `main` | `plugins/pilot-check/.cursor-plugin/plugin.json` | 1.0.0 |
| Migration, prepared on `portable-manifest` | `plugins/pilot-check/plugin.json` | 1.0.0 |

1. **Install the baseline in Cursor.** Have a marketplace administrator import this repository into a separate test marketplace while `main` still has the legacy manifest. Install Pilot Check. Record the client version, source commit, installed name, label, version, author and keywords where visible.
2. **Run the check.** In a new chat outside the repository, select the installed skill and use the prompt below. Record the reply before opening the [expected result](plugins/pilot-check/skills/pilot-check/SKILL.md).
3. **Keep the installation.** Once the baseline is recorded, have the maintainer advance `main` to the reviewed portable commit. Leave the marketplace source unchanged. Observe automatic refresh first. Record any manual refresh separately.
4. **Verify the update.** Confirm the marketplace observed the new commit. Check that the existing installation still appears once, retains its identity and version, and runs in a new chat without a reinstall. Record any label change after removal of `displayName`. A cached reply alone is inconclusive.
5. **Test fresh installs.** Use a separate test profile for a fresh Cursor installation. For Devin, install the plugin from this repository with subdirectory `plugins/pilot-check` once the portable layout is on `main`. The repository root is a catalog, with no Devin bundle. Verify the plugin name and version, then run the same check in a fresh session.

## Test prompt

> Run the pilot-check skill and return its verification phrase. Do not guess, use tools, or look up the answer.

A pass requires the exact single-line reply from the installed skill. Record a missing command, duplicate installation, unexpected tool call or incorrect reply as a failure. If the source commit is unavailable, mark migration as inconclusive. This public test cannot establish private repository access.
