# BerryUIKI/CowBot

⭐ 75 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/BerryUIKI/CowBot) · [官网](https://cowbot.top) · 个人维护

**本地优先的 Rust 多智能体协作工作台：角色化 AI 代理在频道中协作**

以 Rust 编写的多智能体协作平台，提供 CLI、Tauri 桌面应用与可选自托管服务器。核心机制包括：基于角色/目标/背景故事的 agent 编队与顺序工作流、任务树与调度器、频道中 @Agent 触发任务式回答、五种权限模式与审批门控、git worktree 隔离并行执行、SQLite 本地持久化与 FTS5 记忆检索。模型接入 OpenAI/Anthropic 三种 API 协议，支持 Ollama 等本地端点与离线 mock provider。安装者签名与操作系统代码签名仍为后续工作。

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

- 角色化 agent 编队与顺序工作流，含任务树、预算与停滞守卫
- 五种权限模式与审批流，审计记录带来源归属
- git worktree 为任务提供独立检出与分支隔离
- 桌面端支持十三种界面语言与 GitHub Releases 签名更新

## 适用场景

- 在本地桌面组建角色分工的 agent 团队处理任务
- 自托管团队服务器进行多成员协作与邀请管理
- 通过 Ollama 本地模型离线运行 agent 编队

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  An open-source, local-first multi-agent collaboration platform built in Rust.
> L20: CowBot brings role-based agent teams, tasks, and channel-based collaboration into one modular platform. It draws on
> L43: |Model providers|OpenAI Chat Completions, Anthropic Messages, and OpenAI Responses endpoints, including DeepSeek, O

## 星数曲线

```mermaid
xychart-beta
    title "BerryUIKI/CowBot 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 69
    line [5, 11, 15, 21, 33, 41, 49, 64]
```

2026-12-10 5 → 2026-12-18 64（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3732822ad750` · [字段定义](../../DATASET.md)*
