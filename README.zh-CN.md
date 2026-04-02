# Batch Migration Orchestrator

[English](./README.md) | 简体中文

Use when the user wants a large, mechanical change split into many independent units and executed in parallel with isolated workers and PRs.

## 这个技能是做什么的

Batch Migration Orchestrator 把 Claude Code 中可复用的一类工作流提取成独立 skill 仓库，方便在不同智能体环境里直接安装、复用和持续维护。

## 核心特点

- 聚焦单一能力边界，适合公开分发
- 仓库根目录就是 skill 根目录
- 内置 `agents/openai.yaml` 元数据
- 保留来源说明，便于追踪提取依据
- 提供中英文双语 README

## 擅长场景

- Plan and parallelize broad codebase migrations
- 执行 `SKILL.md` 中定义的标准工作流
- 为智能体或操作者提供稳定、可复用的输出

## 示例请求

- Migrate this monorepo from Jest to Vitest in parallel.
- Split this bulk API rename into independently shippable work units.

## 工作流程

1. Inspect the repo to find every affected area, convention, and dependency.
2. Split the change into independent units by module, directory, or subsystem.
3. Define an end-to-end verification recipe for each unit.
4. Launch workers in parallel only when their write scopes do not overlap.
5. Track completion, collect PRs or patches, and summarize failures.

## 输入

- Migration goal
- Affected modules or directories
- Verification expectations
- Branch or PR policy

## 输出

- Work decomposition plan
- Parallel worker prompts
- Status tracking summary
- PR or patch rollup

## 成功标准

- Every unit has a clear scope.
- No worker write conflicts exist.
- Each unit includes verification.

## 不适用场景

- One-off tiny edits
- Tightly coupled refactors that must land as one patch

## 安装方式

### 作为独立 skill 使用

克隆本仓库，并将仓库根目录放入兼容的 skill 目录即可。

### 从合集仓库使用

该 skill 也收录在总仓库中：

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## 仓库结构

- `SKILL.md`：技能主定义
- `README.md`：英文说明
- `README.zh-CN.md`：中文说明
- `agents/openai.yaml`：面向智能体 UI 的元数据
- `references/`：来源与补充说明
- `LICENSE`：开源许可证

## 来源说明

Derived from Claude Code bundled skill logic in `src/skills/bundled/batch.ts`.

## 相关项目

- 总仓库：[claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- 当前仓库：[batch-migration-orchestrator-skill](https://github.com/wimi321/batch-migration-orchestrator-skill)
