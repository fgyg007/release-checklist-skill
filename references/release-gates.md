# Version Release and Deployment Gates

Read for release readiness, version publishing, or deployment. Apply only the gates relevant to the target and project requirements. Preflight is read-only; execution and post-release checks apply only to authorized release actions.

## Build the Release Contract

Identify:

- repository, branch, base branch, commit, version, and target environment;
- included features, fixes, migrations, and documentation;
- required checks from project instructions and CI;
- owners of machine checks and subjective human acceptance;
- deployment mechanism, backup, rollback, and post-release monitoring.

Do not invent release requirements when the project has an authoritative checklist. Surface conflicts instead.

## Run Preflight Gates

### 1. Source and Scope

- Inspect Git status, branch, remotes, upstream, recent commits, and diff against the intended base.
- Preserve unrelated dirty changes and exclude them from commits.
- Check generated files, lockfiles, migrations, and configuration changes for completeness.

### 2. Quality Evidence

- Run the project’s focused and full tests as appropriate.
- Run type checks, lint, build, packaging, and static analysis required by the project.
- Use `webapp-qa` for critical browser journeys and keep subjective checks in a human checklist.
- Do not reuse stale results as fresh release evidence.

### 3. Data and Compatibility

- Review schema migrations, data transformations, downgrade or rollback constraints, API compatibility, and client-version compatibility.
- Verify backups before irreversible or production data changes.
- Confirm migration ordering and idempotency where applicable.

### 4. Configuration and Security

- Compare required environment variables and secrets by name, never by exposing values.
- Scan the intended public diff and artifacts for credentials and private paths.
- Check authorization, feature flags, external providers, certificates, and rate or quota assumptions affected by the release.

### 5. Release Artifacts

- Verify version numbers, changelog, release notes, documentation, licenses, generated packages, and provenance required by the project.
- Ensure documentation describes actual completed behavior rather than planned work.

### 6. Operations

- Confirm deployment steps, health checks, rollback trigger, rollback procedure, monitoring window, and responsible actor.
- For infrastructure-specific execution, use the applicable infrastructure skill and retain this skill as the release gatekeeper.

## Decide the Gate

Classify the release as:

- **GO:** every required gate has current evidence and no unresolved blocker.
- **CONDITIONAL:** releasable only after named conditions or human acceptance.
- **NO-GO:** one or more blockers make release unsafe or incomplete.

List evidence and blockers. Never convert an unknown or untested gate into a pass.

## Verify After Release

- Confirm deployment or publication status from the authoritative system.
- Run smoke tests on critical journeys and health endpoints.
- Check logs and monitoring for new errors during the agreed observation window.
- Verify version and migration state.
- Update current project state, append release history, and preserve acceptance evidence using the project’s documentation authority.
- State rollback readiness and any continuing watch items.

## Report

Provide:

1. mode and exact release target;
2. GO, CONDITIONAL, or NO-GO decision;
3. gate evidence and command outcomes;
4. blockers, owners, and next actions;
5. external actions actually performed and their identifiers;
6. post-release verification and remaining risk.

