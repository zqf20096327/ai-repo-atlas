# inyue946983/kiko

⭐ 4 · Python · 推送 2027-01-01 · [GitHub](https://github.com/inyue946983/kiko) · [官网](https://kiko.ainyue.com) · 个人维护 · 中文 README

**本地优先的原生 AI 编码 agent 协作工作台**

一个运行于 macOS 的原生桌面工作台，让用户在同一界面内并行运行本机已安装的多个编码 agent（Claude Code、Codex、Cursor Agent、Copilot 等），通过 agent 自身协议（JSON 流、RPC、ACP）驱动，复用用户已有的本地订阅，不代理或劫持 API key。核心机制包括 Git Worktree 隔离避免并行冲突、上下文由用户控制（可编辑回复、排除轮次、压缩工具轨迹）、统一的 diff 审查与标注。依赖：Apple Silicon 且本机至少装有一个受支持的编码 agent；桌面源码私有维护，本仓库为分发与插件生态仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 agent 自身协议驱动本地已安装的多个编码 agent
- Git Worktree 隔离实现多 agent 并行而互不覆盖
- 用户可控上下文：编辑回复、排除轮次、工具轨迹压缩
- Rust 原生客户端与后台守护进程，支持 SSH 远程 daemon 与 iOS E2EE 远程控制

## 适用场景

- 同时运行多个编码 agent 对比不同实现方案
- 中途切换 agent 而保留整理好的上下文
- 在统一工作台里审查与标注各 agent 产出的 diff

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: Kiko doesn't try to reinvent those agents. It gives them a shared workbench—each native agent runs at full strength
> L42: Kiko drives the native coding agents installed on your machine directly through their own protocols (JSON streams, 
> L68: **Requirements**: macOS on Apple Silicon (`arm64`) and at least one supported native coding agent installed locally

## 星数曲线

```mermaid
xychart-beta
    title "inyue946983/kiko 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f6198c11906b` · [字段定义](../../DATASET.md)*
