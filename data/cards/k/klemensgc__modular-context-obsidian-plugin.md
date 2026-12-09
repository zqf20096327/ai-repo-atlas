# klemensgc/modular-context-obsidian-plugin

⭐ 104 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/klemensgc/modular-context-obsidian-plugin) · 个人维护

**把 Obsidian 库变成 LLM 知识库并挂载 G-Suite MCP 服务器的插件**

Obsidian 插件，包含两部分：一是将 vault 按 Sources→Wiki→Schema 结构组织为知识库，内置多终端布局（最多 8 个会话）、技能侧栏、agent 追踪与会话字形，运行真实 PTY 终端；二是多账号 Google Workspace MCP 服务器，将 Gmail、Calendar、Drive、Docs、Sheets、Slides 暴露为 25 个工具供 Claude Code 调用，采用 OAuth 2.0 + PKCE，token 经 Electron safeStorage 加密存储于系统钥匙串，声明无遥测。安装需 Obsidian ≥0.15，官方仅测试 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Obsidian vault 结构化为 Sources→Wiki→Schema 知识库并供多终端 LLM 使用
- G-Suite MCP 服务器提供 25 个工具，支持无限多 Google 账号并行
- OAuth token 经 Electron safeStorage（OS keychain）本地加密，无遥测
- 内置技能库（转写整理、自愈知识库、通信层、CRM 对接 ClickUp）

## 适用场景

- 在 Obsidian 中维护知识库并让 Claude Code 直接读取 vault 上下文
- 多 Gmail/Calendar 账号统一接入 Claude Code 工作流
- 用技能库整理转录稿、生成邮件摘要与会议准备材料

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: > *Your Obsidian vault as LLM-native knowledge base + multi-account Google Workspace (Gmail, Calendar, Drive, Docs, 
> L16: 1. **LLM Knowledge Base** — Your Obsidian vault structured as Sources → Wiki → Schema (Karpathy-aligned framing). M
> L18: 2. **G-Suite MCP Server** — Multi-account Google Workspace (Gmail, Calendar, Drive, Docs, Sheets, Slides) exposed a

## 星数曲线

```mermaid
xychart-beta
    title "klemensgc/modular-context-obsidian-plugin 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-02", "2026-12-09"]
    y-axis "stars" 100 --> 105
    line [101, 102, 103, 104]
```

2026-11-10 101 → 2026-12-09 104（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0dcd8862960f` · [字段定义](../../DATASET.md)*
