# evenworkspace/even

⭐ 6 · Rust · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/evenworkspace/even) · [官网](https://even.dev) · 组织维护

**给用户与 AI agent 共用的桌面工作区应用**

基于 Tauri（React 前端 + Rust 后端）的桌面应用，将终端、浏览器、本地 AI 模型与 agent 工具整合在单窗口中。agent 可在真实终端面板运行命令、通过 MCP 工具驱动完整浏览器、一键以 Docker 部署自托管服务（n8n/Postgres/Grafana/Ollama/Qdrant 等），并可调用 1000+ SaaS API，密钥保存在设备端 vault。默认拒绝策略、签名包、git worktree 隔离与哈希链审计账本构成治理机制。当前为开放 beta，提供 macOS/Windows/Linux 下载，源码需 Node 20+ 与 Rust 构建。部分可选服务（电话中继、跨设备同步、marketplace、团队功能）托管在官方服务器，应用可脱离它们运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 与用户共享同一终端与浏览器，通过 MCP 工具操作页面
- 基于 llama.cpp 的本地模型支持完全离线 agent 运行
- Even Connect 将 1000+ SaaS API 暴露为 agent 工具，密钥存设备端 vault
- 默认拒绝权限、签名包、hash-chain 审计账本等治理机制

## 适用场景

- 在本地桌面让 agent 代为执行终端命令与浏览器操作
- 一键 Docker 部署 n8n/Postgres/Ollama 等自托管服务
- 完全离线环境下运行本地模型的 agent 工作流
- 需要审计与权限隔离的多 agent 管理场景

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The agent-native workspace.** A native terminal, a real browser agents can drive, one-click self-hosted services, 
> L5: Even is a desktop app where you and your AI agents work side by side. Agents get the same tools you use, not a chat 
> L17: - **Local AI models.** Models built on llama.cpp for fully offline agent work, with recommendations based on your m

## 星数曲线

```mermaid
xychart-beta
    title "evenworkspace/even 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-05 4 → 2026-12-25 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5535153ad95a` · [字段定义](../../DATASET.md)*
