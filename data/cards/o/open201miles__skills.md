# open201miles/skills

⭐ 11 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/open201miles/skills) · [官网](https://github.com/ellmos-ai/skills#readme) · 组织维护

**面向 agent 运行时的可移植 SKILL.md 技能库与目录**

open201miles 生态的可复用技能目录，收录 142 个公开技能（另追踪 380 个），按 assist/dev/education/game-dev/infrastructure 等类别组织，采用 Anthropic 兼容的 SKILL.md 格式，元数据写在 YAML frontmatter 中，无需中央注册表即可读取来源、兼容性与依赖。声称零出站（Zero-Egress）、本地优先、纯 Python 标准库实现，附 455 个 Pytest 测试与机器可读目录 registry/components.json。使用方式为将技能目录复制进 agent 的 skills 目录（如 ~/.claude/skills/）。README 以六种语言提供，通过 llms.txt 供爬虫与 LLM 读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 142 个公开 SKILL.md 技能，按类别子文件夹组织
- YAML frontmatter 自带元数据，可被运行时直接读取
- 声称零出站、本地优先、纯 Python 标准库（无外部运行时依赖）
- 机器可读目录 registry/components.json 与 llms.txt

## 适用场景

- 为 Claude Code/Codex 等 agent 寻找可复用的工作流技能
- 隔离/受监管环境下以本地优先方式使用 agent 技能
- 按 CONVENTIONS.md 编写并测试自定义技能

## 场景标签

`Agent 框架` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L16: > Portable AI skill library for Claude Code-style `SKILL.md` workflows, Codex-compatible agent setups, BACH, AGY/Ge
> L49: This repository is the reusable skill catalog of the open201miles ecosystem (formerly ellmos). It contains standalo
> L161: The current public catalog contains 142 public runtime skills (380 tracked across local suites):

## 星数曲线

```mermaid
xychart-beta
    title "open201miles/skills 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4f1a70d67d2b` · [字段定义](../../DATASET.md)*
