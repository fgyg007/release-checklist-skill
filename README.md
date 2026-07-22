# Release Checklist

An evidence-based Codex / Claude Code skill for coordinating software releases from preflight through post-deploy verification.

## Modes

- **Preflight:** read-only checks; no edits, commits, pushes, PRs, merges, tags, publication, deployment, restarts, or migrations.
- **Prepare:** fix authorized blockers and update release artifacts without external publication or deployment.
- **Release:** perform only the external actions explicitly authorized by the user.

## Gates

- source branch, diff, and release scope
- tests, type checks, lint, build, packaging, and QA
- migrations, compatibility, backup, and rollback readiness
- configuration names, secrets scanning, and security assumptions
- version, changelog, documentation, and release artifacts
- deployment health, smoke tests, monitoring, and release records

The final decision is **GO**, **CONDITIONAL**, or **NO-GO**. Unknown or stale evidence never counts as a pass.

## Install

```bash
git clone https://github.com/fgyg007/release-checklist-skill.git ~/.codex/skills/release-checklist
```

For Claude Code:

```bash
git clone https://github.com/fgyg007/release-checklist-skill.git ~/.claude/skills/release-checklist
```

## Use

```text
Use $release-checklist to run a read-only preflight for this release. Do not commit, push, or deploy.
```

```text
Use $release-checklist to prepare this version, fix blockers, and update release notes, but do not publish yet.
```

```text
Use $release-checklist to commit and push the approved release. Do not deploy.
```

## License

[MIT](LICENSE)
