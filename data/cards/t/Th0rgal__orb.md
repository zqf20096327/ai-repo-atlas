# Th0rgal/orb

⭐ 735 · Lean · 推送 2026-12-05 · [GitHub](https://github.com/Th0rgal/orb) · [官网](https://orb.thomas.md) · 个人维护

**统一管理 AI 提供商、机器与 agent 运行环境的客户端**

Orb 是桌面（macOS/Linux）与 Android 客户端，配合后端 Core（原 sandboxed.sh）使用：用户连接订阅账号、API key 与本地硬件，从本机、私有服务器或云代理三种执行模式中选择，运行 Claude Code、Codex、OpenCode、Grok 等 agent 运行环境。提供项目与任务组织、对话接力、/btw 侧栏副 agent、中断恢复与跨机工作区迁移。后端用 Lean 4 实现决策内核并附形式化证明，客户端不打包 Chromium，依赖 SQLite 水合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种执行模式：本机、私有云服务器、云代理（Hermes/Grok Bot/Cursor Cloud）
- 接入 Claude Code/Codex/OpenCode/Grok 等运行环境并可切换模型与配置
- 订阅账号接入经 OAuth 认证，由 CLIProxyAPI Plus 代理路由与轮换
- 桌面端不打包 Chromium/Node.js，用 Lean 4 决策内核与 WebKit 原生壳

## 适用场景

- 把本地订阅与 API key 统一接入多个 coding agent 运行环境
- 在桌面或 Android 上远程编排私有服务器上的 agent 任务
- 长任务跨机器迁移与中断后自动恢复

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  All your AI providers, machines, and agent harnesses in one place.
> L6:  Connect your subscriptions, API keys, and local hardware to your machines, and orchestrate every agent harness from
> L84: **Orb is the client; Core is its backend.**

## 星数曲线

```mermaid
xychart-beta
    title "Th0rgal/orb 星数(近 18 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 514 --> 755
    line [534, 709, 713, 714, 716, 717, 718, 720, 719, 720, 723, 724, 725, 729, 730, 733, 735, 735]
```

2026-11-06 534 → 2026-12-06 735（+201）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ec52256f080d` · [字段定义](../../DATASET.md)*
