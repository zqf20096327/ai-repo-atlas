# different-ai/openwork

⭐ 24,895 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/different-ai/openwork) · [官网](https://openworklabs.com) · 组织维护

**开源的 Claude Cowork 替代桌面应用：AI 代理直接处理本地文件**

基于 OpenCode 构建的跨平台（macOS/Windows/Linux）桌面应用，AI 代理可直接在用户本地文件上执行任务；支持接入 50+ 模型提供商并使用自有 API key，也可连接任意 OpenAI 兼容服务器。核心机制：以 MCP 服务器形式暴露技能、插件与连接（search/execute capability、skills 读写四个工具），使同一套能力可复用于 Claude Code、Codex、Cursor 等已有代理；团队侧提供 Den 控制面管理成员、模型访问与技能市场，支持自托管。桌面应用为 MIT 许可，ee/ 目录（Den）为 source-available 许可且生产使用需订阅，5 人以下组织免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面端代理直接操作本地文件，支持 macOS/Windows/Linux
- OpenWork MCP 将技能、插件与 Google Workspace/Microsoft 365 能力注入任意兼容代理
- Den 控制面支持成员/团队管理、模型访问控制与技能市场发布
- Claude 兼容插件与 MCP 配置可从 Cowork 迁移

## 适用场景

- 让 AI 代理在本地工作区直接处理我的文件
- 在 Claude Code/Codex/Cursor 之间共享同一套技能和 MCP 连接
- 团队统一管理可用的模型、技能与桌面策略
- 在自建基础设施上托管团队控制面

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: OpenWork is the free, open-source alternative to Claude Cowork and Codex: a desktop app for macOS, Windows, and Linu
> L40: The OpenWork MCP brings your assigned skills, plugins, MCP connections, Google Workspace, and Microsoft 365 capabil
> L103: - **Everything outside `ee/` is MIT** — the desktop app and core platform are open source, free for any use.

## 星数曲线

```mermaid
xychart-beta
    title "different-ai/openwork 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 24629 --> 24919
    line [24653, 24661, 24668, 24683, 24699, 24716, 24743, 24750, 24755, 24757, 24770, 24782, 24792, 24810, 24820, 24824, 24833, 24843, 24854, 24864, 24874, 24881, 24893, 24895, 24895]
```

2026-12-03 24,653 → 2026-12-29 24,895（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `52554594fe15` · [字段定义](../../DATASET.md)*
