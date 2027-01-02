# superaligned-to/superaligned

⭐ 21 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/superaligned-to/superaligned) · [官网](https://superaligned.to) · 组织维护

**给 AI 编码工具提供本地共享记忆层：一次告知，多端可用**

开源的本地 agent 记忆层：将 Claude Code、Codex、Cursor 等 AI 工具连接到同一份长期记忆，事实、决策与偏好集中存储在本机 ~/.superaligned。读取路径用 BM25 检索与图遍历，不调用 LLM；写入支持修订历史与时间回溯读取；通过 ACLP 钩子协议与 MCP 服务器自动注入上下文并做后台记忆抽取（可选，需配置模型）。安装脚本自动接入已有工具，提供 CLI、HTTP API 及 TypeScript/Rust SDK，支持本地、Personal Cloud 同步或 Docker Compose 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多工具共享一份本地记忆，读取路径无 LLM 调用
- 双时态图引擎：按 revision/as_of 时间回溯，修正保留历史
- ACLP 生命周期钩子自动注入上下文并触发记忆抽取
- 提供 CLI、HTTP API、MCP 与 TypeScript/Rust 官方 SDK

## 适用场景

- 让多个 AI 编码工具共享同一份项目约定与偏好记忆
- 无需账号和 API key，在本机运行 agent 记忆服务
- 需要带历史版本与时间回溯的记忆存储
- 在容器/VPS 上以 Docker Compose 自托管部署

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: Superaligned connects Claude Code, Codex, Cursor and other AI tools to one memory.
> L108: An open-source memory layer for AI agents. It stores facts, decisions, and preferences in one place on your machin

## 星数曲线

```mermaid
xychart-beta
    title "superaligned-to/superaligned 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 22
    line [3, 4, 6, 10, 13, 16, 19, 20, 21, 21]
```

2026-12-13 3 → 2027-01-02 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2af8b9c25fa8` · [字段定义](../../DATASET.md)*
