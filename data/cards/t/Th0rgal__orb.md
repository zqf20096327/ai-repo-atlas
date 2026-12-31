# Th0rgal/orb

⭐ 741 · Lean · 推送 2026-12-30 · [GitHub](https://github.com/Th0rgal/orb) · [官网](https://orb.thomas.md) · 个人维护

**为开发者提供统一管理 AI 提供商、机器与 agent 运行环境的客户端**

Orb 是一个多 agent 编排平台的客户端（桌面端与 Android 端），后端为 Core，负责项目记录、任务历史与远程执行服务。用户可将订阅账号、API key 与本地/远程机器接入，选择 Claude Code、Codex、Antigravity、OpenCode、Grok 等 harness 以及执行模式（本机、私有云、云端 agent）。后端决策内核以 Lean 4 形式化验证，桌面端不打包 Chromium/Node.js，使用 Lean 4 daemon 与 SQLite 提供 transcript 读取。iOS 应用已停止维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本机、私有云、云端 agent 三种执行模式与多 harness 切换
- 订阅账号接入与多账号路由代理（CLIProxyAPI Plus）
- 后端编排决策内核以 Lean 4 形式化验证
- 桌面端原生 shell，不打包 Chromium/Node.js

## 适用场景

- 从桌面或 Android 统一管理多个 coding agent 的运行
- 将自有服务器注册为 agent 执行机器
- 在多个订阅账号间路由模型推理

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  All your AI providers, machines, and agent harnesses in one place.
> L6:  Connect your subscriptions, API keys, and local hardware to your machines, and orchestrate every agent harness from
> L88: **Orb is the client; Core is its backend.**
> L137: |`Th0rgal/orb` *(this repo)*|Multi-agent orchestration platform (`OrbCore`, `OrbNode`, `OrbLocald`) backed by a fo

## 星数曲线

```mermaid
xychart-beta
    title "Th0rgal/orb 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 728 --> 743
    line [729, 730, 733, 735, 736, 737, 738, 740, 741, 742, 741, 741]
```

2026-12-02 729 → 2026-12-31 741（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2fddbdc2726c` · [字段定义](../../DATASET.md)*
