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
5. **Test a fresh Cursor install.** Use a separate pilot user who has never installed the plugin. Preserve the original installation for later update testing.

## Test Devin Marketplace discovery

The root Devin bundle offers Pilot Check as an optional plugin. The [source](.devin-plugin/plugin.json) omits both `sha` and `ref`, so it [tracks the default branch](https://docs.devin.ai/cli/extensibility/plugins/overview). The pilot tests whether an individual installation also follows that branch.

1. Before installing anything, open [Devin Customize](https://app.devin.ai/customize) in a clean test account. Under **Myself → Plugins**, record whether `pilot-check` appears in the installed list or in **Marketplace**. Avoid direct installation until the discovery test is complete.
2. Under **Myself**, choose **Add plugin → From repository**. Enter `First-horizon/digital-product-ops-marketplace-pilot` and leave the subdirectory empty. Review the source and scope. Stop if the preview proposes additional components or a required child. A personal installation syncs across signed-in devices.
3. Confirm the root bundle is installed and indexing has completed without errors. If needed, use **Plugin settings → Reindex plugins**. Search **Marketplace** for `pilot-check` again. Record the bundle and child separately. A missing card after personal registration leaves team discovery unverified.
4. **Team test.** In an authorized, isolated Devin test organization, have an administrator register the root at organization scope. Verify with a separate member account that has never installed either plugin. Check whether the member sees an installable Pilot Check card before any direct install. If an explicit organization offer is needed, record that separately. Do not require the plugin for all members to simulate discovery.
5. **Pass criterion.** A member finds the child in Marketplace and installs it from its card without entering a repository or path. In a new [Devin Local](https://docs.devin.ai/desktop/devin-local/customizations) conversation in an empty folder, run `/pilot-check:pilot-check` and compare the reply with the skill. Record any unexpected automatic installation separately.
6. **Diagnostic only.** After recording discovery results, a separate test account can try adding the same repository with subdirectory `plugins/pilot-check`. This tests direct installation only.

## Test updates on an existing installation

1. After the bundle reaches version 1.0.2, use **Plugin settings → Reindex plugins** in Devin Customize. Confirm the bundle version. The repository still serves Pilot Check 1.0.1 at this stage. A previously pinned installation may show 1.0.0.
2. Under **Myself → Plugins → Plugin settings → Edit manifest**, inspect the `plugins/pilot-check` entry without saving changes. Record whether it has a `sha`, a `ref`, or neither. Compare with the original personal pin. Keep private account details out of test reports.
3. If the old pin remains, preserve that result. Test a fresh opt-in with a separate account or reinstall only Pilot Check from its Marketplace card. Keep the root bundle installed. Inspect the new personal entry again before releasing another skill version. If Devin assigns a SHA again, record it and pause.
4. Establish the baseline by running `/pilot-check:pilot-check` in a new Devin Local conversation. After a separate plugin-only release, compare new replies in Cursor and Devin before and after restart. Leave the bundle unchanged. Record any manual intervention separately.

## Test prompt

> Run the pilot-check skill and return its verification phrase. Do not guess, use tools, or look up the answer.

A pass requires the exact single-line reply from the installed skill. Record a missing command, duplicate installation, unexpected tool call or incorrect reply as a failure. If the source commit is unavailable, mark migration as inconclusive. This public test cannot establish private repository access.
