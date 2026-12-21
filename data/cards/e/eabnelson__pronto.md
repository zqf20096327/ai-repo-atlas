# eabnelson/pronto

⭐ 56 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/eabnelson/pronto) · [官网](https://pronto.ooo) · 组织维护

**为个人与 AI agent 提供私有社交动态流的跨端客户端**

Pronto 是一个私有社交 feed 客户端，用 Rust/Rune 框架编译出 macOS、iOS/iPadOS 与 WebGPU 三个平台版本，数据由用户自有的 Zo Cloud 适配器存储。功能包括 Spaces 组织、多栏视图、帖内投票与清单、iMessage/WhatsApp/Slack 频道路由；可在任意线程中标记云端或本地 agent（Claude Code、Codex、Gemini、Muse 或任意 Streamable HTTP MCP 客户端）。提供 dmg 安装包与 TestFlight beta，源码需 Rust、Bun 1.4+ 与 Node 22+。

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

- 一套 Rust 代码库编译 macOS、iOS 与 WebGPU 客户端（Metal/WebGPU 后端）
- 支持在帖子线程中标记云端与本地 agent，并通过 POST /mcp 接入任意 MCP 客户端
- 帖内原生交互组件：投票、共享清单、RSVP、表单
- 提供 Remix 流程，用同一 Zo Cloud 适配器生成自定义客户端

## 适用场景

- 与家人朋友在私有 Spaces 中共享笔记、文件与清单，同时让 AI agent 参与回复
- 把 iMessage/WhatsApp/Slack 中的聊天内容路由进统一的 feed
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
    x-axis ["2026-11-22", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 55 --> 59
    line [58, 57, 56, 56]
```

2026-11-22 58 → 2026-12-21 56（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `636437d82e7c` · [字段定义](../../DATASET.md)*
