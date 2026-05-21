# plan-before-change — Claude Code Skill

## 这是什么？

一个 Claude Code 技能（skill），强制要求 **在改动任何代码之前，先给出修改方案并获得用户批准**。

## 为什么需要它？

直接用 Claude Code 改代码时，AI 有时会直接动手修改文件，改完之后你才发现影响了不该影响的东西，或者改的方向不对。这个 skill 充当一道 **守门人**，确保：

1. **先想后做**：AI 必须先调研代码，理解上下文，再出方案
2. **风险评估**：明确告知这个改动可能影响哪些功能、风险多高
3. **预期对齐**：你看到方案后，确认方向正确再让 AI 动手

## 方案模板（AI 会按这个格式输出）

```
## 改动方案

### 风险评估
| 影响范围 | 风险等级 | 说明 |
|----------|----------|------|
| xxx      | 低/中/高 | xxx  |

### 预期效果
- 达成: xxx
- 验证方式: xxx
- 不变项: xxx

### 改动范围
- path/to/file1 — xxx
- 预估行数: +N / -M
- 范围等级: 单文件微调 / 多文件小改 / 中改 / 大型重构
```

## 安装方法

1. 下载 `SKILL.md`
2. 放到 `~/.claude/skills/plan-before-change/` 目录下
3. 重启 Claude Code 或开启新会话

```bash
mkdir -p ~/.claude/skills/plan-before-change
cp SKILL.md ~/.claude/skills/plan-before-change/
```

## 触发条件

当你说以下任何话时，skill 自动激活：

- "改一下 XX" / "修改 XX" / "改代码"
- "fix this bug" / "change X to Y"
- "implement XX feature" / "add XX"
- "重构 XX" / "优化 XX"
- 任何涉及修改源文件、配置文件、数据库结构的请求

## 批准关键词

方案出示后，回复以下任意词即可让 AI 开始执行：

- "可以" / "开始" / "同意" / "go ahead" / "approved"

## 文件结构

```
plan-before-change/
├── SKILL.md      # 技能核心文件（93 行）
└── README.md     # 本说明文件
```
