# Batch Migration Orchestrator

[![Repo](https://img.shields.io/badge/github-batch-migration-orchestrator-skill-181717?logo=github)](https://github.com/wimi321/batch-migration-orchestrator-skill)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Collection](https://img.shields.io/badge/collection-claude--code--skills--extract-blue)](https://github.com/wimi321/claude-code-skills-extract)

Use when the user wants a large, mechanical change split into many independent units and executed in parallel with isolated workers and PRs.

English | [简体中文](./README.zh-CN.md)

## Why This Skill Exists

Batch Migration Orchestrator packages a reusable Claude Code workflow as a standalone public skill repository. It is designed for agent teams that want a well-documented, installable, and maintainable capability rather than an internal prompt fragment.

## Highlights

- Focused, reusable workflow with a clear trigger boundary
- Standalone skill root that works well in agent workspaces
- Agent metadata in `agents/openai.yaml`
- Public provenance back to the extracted Claude Code source
- Bilingual documentation for English and Chinese readers

## What It Is Good At

- Plan and parallelize broad codebase migrations
- Running the workflow described in `SKILL.md` with explicit boundaries
- Producing repeatable outputs for operators and agent runtimes

## Example Requests

- Migrate this monorepo from Jest to Vitest in parallel.
- Split this bulk API rename into independently shippable work units.

## Workflow

1. Inspect the repo to find every affected area, convention, and dependency.
2. Split the change into independent units by module, directory, or subsystem.
3. Define an end-to-end verification recipe for each unit.
4. Launch workers in parallel only when their write scopes do not overlap.
5. Track completion, collect PRs or patches, and summarize failures.

## Inputs

- Migration goal
- Affected modules or directories
- Verification expectations
- Branch or PR policy

## Outputs

- Work decomposition plan
- Parallel worker prompts
- Status tracking summary
- PR or patch rollup

## Success Criteria

- Every unit has a clear scope.
- No worker write conflicts exist.
- Each unit includes verification.

## Non-Goals

- One-off tiny edits
- Tightly coupled refactors that must land as one patch

## Installation

### Use as a standalone skill

Clone this repository and place the repository root in a compatible skill directory.

### Use from a larger collection

This skill is also included in the parent collection:

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## Repository Layout

- `SKILL.md`: canonical skill instructions
- `README.md`: English project overview
- `README.zh-CN.md`: Simplified Chinese project overview
- `agents/openai.yaml`: UI-facing metadata for agent runtimes
- `references/`: provenance and support notes
- `LICENSE`: repository license

## Provenance

Derived from Claude Code bundled skill logic in `src/skills/bundled/batch.ts`.

## Related Projects

- Parent collection: [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- GitHub repository: [batch-migration-orchestrator-skill](https://github.com/wimi321/batch-migration-orchestrator-skill)
