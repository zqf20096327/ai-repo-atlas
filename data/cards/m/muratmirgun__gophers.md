# muratmirgun/gophers

⭐ 11 · Python · MIT · 推送 2026-08-11 · [GitHub](https://github.com/muratmirgun/gophers) · 个人维护

**面向 AI 编码代理的 26 个 Go 语言编码技能集**

将 Go 社区实践整理为 26 个 SKILL.md 格式的可触发技能，按基础、并发、Web/API、数据与可观测性、质量流程五组组织，供 Claude Code、Gemini CLI、opencode 等代理加载。每个技能含触发描述、规则出处引用（Effective Go、Google/Uber 风格指南）、代码示例与自检清单，仅 1 个技能（/go-code-review）可用户手动调用。以 Agent Plugins 1.0.0 清单打包，附 validate.sh 校验脚本；技能为纯 markdown，也可作为任意 LLM 的系统提示使用。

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

- 26 个 SKILL.md 技能按五类意图分组，各有显式触发条件
- 每条规则引用社区出处，技能末尾附可验证清单
- 以 Agent Plugins 1.0.0 清单打包，兼容 Claude Code/Gemini CLI/opencode 三类客户端
- 提供 scripts/validate.sh 一键校验包结构与技能格式

## 适用场景

- 让 Claude Code 在写 Go 代码时按触发条件加载对应风格技能
- 用 /go-code-review 对 diff 做逐主题代码审查
- 把技能 markdown 作为系统提示用于其他 LLM 代理

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **26 production-grade Go skills for Claude Code, Gemini CLI, and opencode.**
> L96: ## 📦 Skills Catalog
> L221: Yes. The skills are plain markdown — usable as system prompts for any LLM. The plugin manifests just automate disc

## 星数曲线

```mermaid
xychart-beta
    title "muratmirgun/gophers 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-21"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-13 10 → 2026-12-21 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `79d2b35b4641` · [字段定义](../../DATASET.md)*
