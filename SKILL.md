---
name: plan-before-change
description: This skill must be used whenever the user asks to modify, edit, change, add, delete, fix, refactor, implement, or update any code, file, or configuration. It enforces a mandatory plan-before-code workflow. Use this skill when the user says "改代码", "修改", "改一下", "fix this", "change X", "modify", "update", "implement", "add feature", "删除", "重构", "refactor", "优化", "修复 bug", or makes any request that implies editing source files. This skill should trigger BEFORE any Edit or Write operation.
---

# Plan Before Change

Before making any code or file change, present a structured plan to the user for approval.
**Do not call Edit or Write until the user confirms the plan.**

## Plan Format

Present every plan using this exact three-section structure:

### 1. 风险评估 (Risk Assessment)

- List every file, function, or module that could be affected by this change.
- For each, state whether the impact is **无影响** / **低风险** / **中风险** / **高风险**.
- Specifically call out:
  - Downstream consumers that depend on the code being changed.
  - Shared utilities or helpers whose callers might break.
  - Database schema, API contract, or config file side effects.
  - UI regressions if the change touches frontend code.
- If the risk is **低风险 or below**, include a one-line explanation of why.
- If **中风险 or above**, describe the failure mode and how to mitigate.

### 2. 预期效果 (Expected Outcome)

- What the change will accomplish — stated as observable behavior, not implementation detail.
- How to verify it worked (what to check after the change is applied).
- What should NOT change (things that must stay the same).

### 3. 改动范围 (Scope)

- List every file that needs to be modified, with a one-line summary per file.
- Estimate total lines added / changed / deleted.
- Classify scope as: **单文件微调** / **多文件小改** / **多文件中改** / **大型重构**.
- Note any new files that will be created.

## Plan Template

Use this template verbatim:

```
## 改动方案

### 风险评估
| 影响范围 | 风险等级 | 说明 |
|----------|----------|------|
| xxx | 低/中/高 | xxx |

### 预期效果
- 达成: xxx
- 验证方式: xxx
- 不变项: xxx

### 改动范围
- `path/to/file1` — xxx
- `path/to/file2` — xxx
- 预估行数: +N / -M
- 范围等级: xxx
```

## Workflow

1. User requests a code change.
2. **Stop.** Do not edit anything. Investigate the codebase to understand the change.
3. Present the plan in the format above.
4. Wait for the user to say "可以", "开始", "同意", "go ahead", "approved", or similar.
5. Only after explicit approval, proceed with the implementation.

## What Counts as a Code Change

This applies to ALL of the following, regardless of size:

- Editing an existing file (Edit tool)
- Creating a new file (Write tool)
- Deleting code or files
- Changing configuration files (.json, .yaml, .env, .toml, etc.)
- Modifying SQL, database schemas, or migration files
- Changing frontend components, styles, or templates
- Adding, removing, or updating dependencies
- Modifying scripts, CI/CD configs, or build files

## Exceptions (Still Require Confirmation)

The only exception: if the user's request already includes a complete, detailed plan covering all three sections (risk, outcome, scope), skip the plan and confirm directly: "你的请求已包含完整方案，我直接执行？"

## Anti-Patterns

- **Do not** edit first and explain later.
- **Do not** assume a "small change" doesn't need a plan — the rule applies to everything.
- **Do not** merge the plan and implementation into one response. Plan first, wait, then implement.
