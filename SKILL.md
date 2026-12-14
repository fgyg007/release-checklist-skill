---
name: release-checklist
description: "Check and execute scoped Git submissions, PR preparation, release preflights, or authorized publishing and deployment. Match checks to the requested action and affected change."
---

# Release Checklist

Coordinate release evidence without treating a preflight as permission to publish.

## Select the Mode

- **Preflight:** inspect and report only. Do not edit, commit, push, create a PR, merge, tag, publish, deploy, restart services, or migrate data.
- **Prepare:** fix authorized blockers and update release artifacts, but do not perform external publication or deployment unless separately authorized.
- **Release:** execute only the external actions explicitly requested by the user. Authorization for one action does not imply another.

Infer the mode from the entire conversation, including existing authorization. State the concrete target and scope briefly; do not ask the user to reconfirm an already authorized action. A readiness question alone remains Preflight.

## Select the Check Scope

- **Commit or push:** inspect the intended diff, branch and destination, preserve unrelated changes, check exposed secrets, and run checks appropriate to the changed files and project requirements. Documentation-only changes normally need content/link checks, not production backups, browser QA, or deployment gates.
- **PR preparation:** additionally inspect the base branch and complete PR diff, relevant CI evidence, and prepare a self-contained description. Creating a PR follows the user's authorization; do not merge or deploy from a PR request alone.
- **Version release or deployment:** apply the relevant release gates below, including data and operations checks when affected. Use the project's authoritative release requirements.

Read [release gates](references/release-gates.md) only for a version release, release readiness assessment, deployment, or a specific check required by the current change. After focused checks pass, expand them only for changed scope, failures, unresolved risk, or project requirements.

For commit/push/PR tasks, execute the requested action once its scoped checks pass, verify the resulting identifier/status, and report that result without a production GO/NO-GO report.

## Execute Authorized Release Actions

Before an external action, verify from the request and prior authorization that its exact target and scope are covered. Ask only if a material authorization or target is missing. Then:

1. include only intended files;
2. rerun any check invalidated by later edits;
3. show or summarize the exact commit/publish/deploy scope;
4. commit, push, create PR, merge, tag, publish, or deploy only as authorized;
5. capture resulting identifiers and URLs;
6. stop the affected action on an unexpected target, missing required credentials, or failing required gates; exclude unrelated changes and continue when they can safely remain untouched.

## Finish the Requested Action

For a commit, push, or PR, report the resulting identifier or URL, focused checks, and material limitations. For a version release or deployment, follow the post-release verification and reporting in [release gates](references/release-gates.md).
