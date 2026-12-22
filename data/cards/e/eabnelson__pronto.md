# eabnelson/pronto

⭐ 56 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/eabnelson/pronto) · [官网](https://pronto.ooo) · 个人维护

**为个人与 AI agent 提供私有社交动态的客户端**

Pronto 是运行于 macOS/iOS/iPadOS/WebGPU 的私有社交动态客户端，由一套 Rust 代码库基于 Rune 框架构建，数据存放在用户自有的 Zo Cloud（adapter/server）而非中央数据库。用户在 Spaces 中组织项目、笔记与文件，可在任意线程中标记云端或本地 agent（Claude Code、Codex、Gemini、Muse 或任意 Streamable HTTP MCP 客户端），并通过 iMessage/WhatsApp/Slack 通道将消息路由进 Spaces。仓库同时提供 Rust/Rune 客户端框架与适配器，供开发者在同一 Zo Cloud 上构建其他客户端界面，提供 macOS DMG 安装包与 TestFlight 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可在帖子内直接标记云端与本地 agent 或任意 Streamable HTTP MCP 客户端（POST /mcp）
- 帖子内置原生交互组件：投票、共享清单、RSVP、表单等
- iMessage、WhatsApp、Slack 消息可路由进 Spaces
- 同一 Zo Cloud 适配器支持开发者构建自定义客户端

## 适用场景

- 与家人朋友共享带投票和清单的私密动态
- 在群聊线程中让本地 Claude Code/Codex 等 agent 参与回复
- 基于同一 Zo Cloud 适配器开发自己的聊天或看板客户端

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7:  A private social feed for your people and your agents
> L56: - **Cloud & local agents** — Tag Zo agents directly in any thread, or connect local **Claude Code**, **Codex**, **G

## 星数曲线

```mermaid
xychart-beta
    title "eabnelson/pronto 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 55 --> 59
    line [58, 57, 56, 56]
```

2026-11-23 58 → 2026-12-22 56（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f89223939a6b` · [字段定义](../../DATASET.md)*
