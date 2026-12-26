# ducks/claux

⭐ 21 · Rust · 推送 2026-12-23 · [GitHub](https://github.com/ducks/claux) · 个人维护

**Rust 终端 AI 编码助手：多供应商模型、工具执行与会话管理**

用 Rust 编写的终端 AI 编码助手，支持流式对话与工具执行（Read/Write/Edit/Grep/Bash/Agent 等）、交互式权限确认、SQLite 会话持久化、上下文压缩与费用统计。通过 Anthropic、OpenAI、Ollama 或任何 OpenAI 兼容端点接入多种模型，提供 TUI/REPL 两种交互模式，内置后台任务、子代理、自动续跑与基于 Makefile/Cargo/pytest 等的项目检查发现机制。面向在终端内使用 AI 辅助编码的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商接入：Anthropic、OpenAI、Ollama 及 OpenAI 兼容端点
- 交互式权限与回合检查点：/diff 查看变更、/undo-turn 回滚
- SQLite 会话持久化与自动上下文压缩
- 按模型 token 用量与 USD 费用统计

## 适用场景

- 在终端里用本地或云端模型进行 AI 辅助编码
- 需要权限控制和变更可回滚的敏感项目协作
- 对多供应商模型统一管理会话与成本

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal-based AI coding assistant written in Rust. Streams responses, executes tools, manages sessions, and stays
> L33: - **Multi-provider** — Anthropic, OpenAI, Ollama, or any OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "ducks/claux 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `03b704cb78b2` · [字段定义](../../DATASET.md)*
