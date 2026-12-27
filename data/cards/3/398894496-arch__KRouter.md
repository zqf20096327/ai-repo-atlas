# 398894496-arch/KRouter

⭐ 81 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/398894496-arch/KRouter) · [官网](https://398894496-arch.github.io/KRouter/) · 个人维护 · 中文 README

**为编码 agent 提供本地 Markdown 记忆与 MCP 服务器**

KRouter 是面向 Claude Code、Codex、Cursor 等 MCP 应用的本地记忆服务器：将每轮对话以纯 Markdown 写入本地库，用 SQLite FTS5 与 vault 链接图索引，写入阶段不调用 LLM；读取时经词法闸门决定是否注入记忆页，回答标注来源页，无匹配时明确拒绝。可选配置 Google AI Studio key 启用 Decision Gate；离线可选安装本地语义检索。支持 Obsidian 直接查看、superseded 规则失效机制与知识库导入（PDF/Word/HTML）。维护者为个人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 LLM 写入路径：纯 Markdown 存储 + SQLite FTS5 与链接图索引
- 回答标注来源 Markdown 页，无匹配时输出 memory: none
- 可选 GEMINI_API_KEY 启用 sub-second Decision Gate，离线静默回退本地模式
- supersedes 前置标记机制与 krouter why 查询解释

## 适用场景

- 让编码 agent 记住此前项目决策并在相关消息时自动召回
- 在 Obsidian 等 Git 版本控制的环境中管理 agent 长期记忆
- 为 Claude Code/Codex/Cursor 提供带引用与拒绝机制的知识库

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7: Local, plain-Markdown memory for Claude Code, Codex, Cursor, Claude Desktop and any MCP app. Every answer names its
> L86: - **Zero-LLM write path:** Every turn is captured locally as plain Markdown (`0` LLM tokens) and indexed with SQLit

## 星数曲线

```mermaid
xychart-beta
    title "398894496-arch/KRouter 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 80 --> 82
    line [81, 81]
```

2026-12-26 81 → 2026-12-27 81（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `26d185c28619` · [字段定义](../../DATASET.md)*
