# 0xAgentive/TickLite

⭐ 4 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/0xAgentive/TickLite) · [官网](https://github.com/0xAgentive/TickLite/releases/latest) · 个人维护

**本地优先的任务/笔记/番茄钟管理器，内置安全 AI agent**

TickLite 是本地优先的个人效率管理器，覆盖任务、子任务、清单、标签、习惯、番茄钟与统计热力图。核心数据存于本地 SQLite，桌面与 Android 均可完全离线运行。AI 部分采用 Proposal-First 机制：内置 agent 仅生成变更提案并经一键撤销回滚，禁止 11 类删除操作，支持 7 种模型接入（OpenAI 兼容 API、Anthropic、Gemini、Ollama 等）；另提供 MCP 服务器（17 个工具）、手机到 PC 的 CLI 中继与最多 10 账户的 VPS 同步服务器。提供 Windows 安装包/便携版、Android APK 与 Linux VPS 同步包，亦可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Proposal-First AI agent：变更提案 diff、一键撤销、11 类删除操作硬禁止
- 7 种模型接入：Claude Code CLI、OpenAI 兼容 API（含 DeepSeek）、Anthropic、Gemini、Ollama 等
- 原生 MCP 服务器（stdio + Streamable HTTP），17 个工具连接本地 SQLite 数据库
- 桌面/Android 离线运行，可选 VPS 同步服务器支持 1–10 个隔离账户

## 适用场景

- 在本地离线管理任务、习惯、番茄钟与笔记
- 让 AI agent 批量整理任务但保留一键撤销与保护名单
- 从手机远程触发 PC 端 AI CLI 任务
- 在自建 VPS 上同步多设备与多账户数据

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: ### *Local-first task, notes, Pomodoro, habits & analytics manager with a safe Proposal-First AI agent, phone-to-PC 
> L34: > **100% Local-First:** the Desktop and Android apps work completely offline out of the box. The VPS Sync Server is
> L69: ### 1. Safe Built-in AI Agent (Proposal-First Diff + 1-Click Undo)

## 星数曲线

```mermaid
xychart-beta
    title "0xAgentive/TickLite 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e6f2d432f816` · [字段定义](../../DATASET.md)*
