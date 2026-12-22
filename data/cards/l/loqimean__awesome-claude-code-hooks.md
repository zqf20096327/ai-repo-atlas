# loqimean/awesome-claude-code-hooks

⭐ 13 · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/loqimean/awesome-claude-code-hooks) · 个人维护

**Claude Code hooks 生态的策展清单：钩子、指南与工具聚合**

面向使用 Claude Code 的开发者，收录围绕其 hooks 生命周期事件（PreToolUse、PostToolUse、SessionStart、Notification、Stop 等）实现的第三方项目。清单按安全防护、通知、可观测性、Git 提交、格式化/测试门禁、语音、会话记忆、框架工具包、跨 agent 运行时等类别组织，每个条目附一句话功能描述。条目多为通过 shell 命令在工具调用前后拦截、阻止或记录行为的钩子，部分同时兼容 Codex、Cursor、Gemini CLI 等运行时。仓库本身不包含实现代码，仅做链接与描述，采用 CC0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 9 个类别组织 hooks/指南/工具条目
- 覆盖 PreToolUse、PostToolUse、SessionStart、Notification、Stop 等官方事件
- 收录跨运行时条目（Codex、Cursor、Gemini CLI 等兼容）
- 官方文档与入门指南单独列出

## 适用场景

- 为 Claude Code 找现成的安全防护钩子，不用从零编写
- 查找会话记录与可观测性的 hooks 实现
- 了解各 agent 运行时通用的 guardrail 生态

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > A curated list of hooks, guides, tools, and examples for Claude Code hooks — the shell-command lifecycle events th
> L114: CC0 — public domain, per awesome list convention.

## 星数曲线

```mermaid
xychart-beta
    title "loqimean/awesome-claude-code-hooks 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-13 10 → 2026-12-22 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b035c9275684` · [字段定义](../../DATASET.md)*
