# ECC for Codex

This supplement applies when loaded explicitly, discovered under this directory, or included by the ECC sync script. A session started at the repository root should not rely on discovery of this child file.

## Model, skills and roles

Respect the active model selection. Discover skills through installed metadata and load the selected workflow on demand. An `agents/openai.yaml` file is optional. Check the active host, permissions and configured roles before delegating. Fall back to direct execution when appropriate. A thread limit is a ceiling, not a target.

## Local settings and sync

- Check connection status in the active host. A server listed in `.codex/config.toml` may be unavailable. Use only relevant tools and avoid transmitting secrets or private context.
- Run `scripts/sync-ecc-to-codex.sh` only when user-wide changes are requested. It combines the root and supplemental instructions in the managed ECC block. Skill installation is separate. Inspect existing settings and back up affected files before syncing.
- The default MCP merge adds missing servers. Review drift warnings. Explicit `--update-mcp` replaces managed entries and can remove nested settings. Confirm the scope includes replacement. Keep unrelated settings intact.

## Verification and security

Check which hooks the host supports, trusts and actually runs. Avoid registering duplicate commands. Keep required CI checks independent of local automation. Retain sandbox protections and the repository's `workspace-write` setting. Validate inputs, protect secrets, run applicable dependency audits with project tools before committing and review the full outgoing diff before pushing.
