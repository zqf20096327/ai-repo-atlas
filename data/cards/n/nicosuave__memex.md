# nicosuave/memex

⭐ 360 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nicosuave/memex) · 个人维护

**为开发者索引并检索本地编码 agent 会话历史的搜索工具**

Memex 将 Claude Code、Codex、Cursor、OpenCode 等约 18 个编码 agent 工具在本地保存的会话记录建立索引，提供 BM25 关键词检索，可选本地嵌入实现语义与混合搜索；支持在原工具中恢复会话、跨机器 SSH 查询、基于本地日志的 token 用量统计，以及通过 MCP server、CLI skill 供 agent 调用检索。另有 macOS 原生应用、Qt 应用、Web UI 与终端 TUI 多种界面。会话迁移功能标注为实验性，token 费用为估算值而非订阅账单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引约 18 个编码 agent 工具的本地会话记录，支持检索与原工具内 resume
- BM25 关键词搜索，可选本地嵌入（CPU/CoreML/CUDA）或 OpenAI 兼容 API 嵌入做混合检索
- 通过 MCP server 与 CLI skill 将结构化检索能力暴露给 agent
- memex dream：向 claude/codex CLI 发送脱敏摘录生成带引用的记忆归纳（默认关闭）

## 适用场景

- 找回在 Claude Code 或 Codex 里做过的历史工作并恢复会话
- 跨多台机器统一搜索 agent 会话历史
- 统计各 agent 工具的 token 用量与成本估算
- 让自己的 agent 通过 MCP 检索过往会话记录

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Search, browse, and revisit your local agent history. Memex indexes conversations
> L135: |MCP server|Give agents structured search and transcript retrieval tools|

## 星数曲线

```mermaid
xychart-beta
    title "nicosuave/memex 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 319 --> 363
    line [322, 328, 329, 330, 333, 335, 338, 339, 338, 339, 344, 345, 346, 347, 353, 354, 355, 360, 360]
```

2026-11-25 322 → 2026-12-24 360（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fd794917dcf0` · [字段定义](../../DATASET.md)*
