# ArtKeyAi/halfdesk

⭐ 15 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ArtKeyAi/halfdesk) · [官网](https://halfdesk.io) · 组织维护

**把 AI 工作流打包成桌面业务应用，由你自己的 agent 运行**

开源（Apache-2.0）跨平台桌面应用，将每个 AI 工作流转成一个 AI Suite：带独立页面、记录、按钮、审批与撤销机制。用户接入自己已有的 agent（Claude Code、Codex、Antigravity、OpenCode），用自有订阅或 API key 驱动；可导入 skill、插件、MCP server 等生成套件，或从签名审核过的 marketplace 安装。本地保存数据，支持定时运行、计划用量监控、按动作类别的审批门，适合单人单机使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个工作流生成独立 AI Suite（页面/记录/按钮/审批），可固定为独立窗口应用
- 接入自有 agent 与 key：Claude Code、Codex、Antigravity、OpenCode（OpenRouter/Ollama/LM Studio）
- 本地优先：数据留在本机，密钥入系统 keychain，不收集使用数据
- 每次运行带 checkpoint 撤销、按金额/发送/发布/删除类别的审批门与本地 MCP 代理

## 适用场景

- 把已在跑的 AI 工作流变成带按钮和记录的业务应用
- 给 SEO、销售、法务、财务等场景用自有订阅跑 agent 任务
- 需要审批和撤销机制管理 agent 的花钱、发布、删除操作
- 在 Claude Code 与 Antigravity 间按用量额度调度工作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Halfdesk is a free, open-source desktop app for Windows, macOS and Linux.
> L8:  It turns each AI workflow into an AI Suite , an app with its own pages, records, buttons and approvals.
> L52: 1. **Connect the AI you already have.** Your own Claude Code or Antigravity, signed in by you; Codex on your OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "ArtKeyAi/halfdesk 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 16
    line [7, 9, 10, 13, 14, 15, 15]
```

2026-12-23 7 → 2027-01-02 15（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d447d0822c1c` · [字段定义](../../DATASET.md)*
