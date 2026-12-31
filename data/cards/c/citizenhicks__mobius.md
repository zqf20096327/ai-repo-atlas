# citizenhicks/mobius

⭐ 700 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/citizenhicks/mobius) · [官网](https://mobius.thinkingsand.dev) · 个人维护

**自托管网关+终端/macOS 客户端的嵌入式 agent 运行时框架**

面向开发者与终端用户的 Rust agent 运行时：由 mobius 核心库（agent 循环、模型提供者、沙箱、checkpoint、中间件）、自托管网关、终端 CLI 与原生 macOS 应用组成。首次启动后台运行本地网关，引导接入模型提供者并打开默认 Bot 对话；提供可复用 Bot 配置（模型/指令/审批策略）、持久化会话、定时任务与子 agent。shell 命令默认在 Seatbelt/Bubblewrap 沙箱执行，不可用即失败。提供 Homebrew、预编译包与 cargo 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 核心 crate 支持以 AgentConfig 组合 ModelRouter、SandboxBackend、CheckpointStore 与 Middleware 栈
- CLI 与 macOS 客户端流式连接自托管网关，关窗后任务继续运行
- shell 命令默认沙箱化（Seatbelt/Bubblewrap），失败即关闭
- 在 20 个 Terminal-Bench 4.0 任务上报告 token 用量与峰值内存数据

## 适用场景

- 在本地 Mac/Linux 上托管 agent 网关并管理 provider 密钥
- 用 Rust crate 构建自己的 agent 或前端
- 在沙箱环境中运行带审批策略的 agent 会话
- 多设备配对远程操作同一网关

## 场景标签

`Agent 框架` `AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source runtime for embedded agents.
> L48:  Clients (macOS app and terminal CLI) stream live events to a self-hosted gateway on Mac or Linux, which runs the m
> L66: Build your own agent or frontend directly on the core `mobius` crate:

## 星数曲线

```mermaid
xychart-beta
    title "citizenhicks/mobius 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 608 --> 713
    line [626, 624, 622, 620, 619, 616, 704, 705, 704, 702, 701, 700, 701, 700, 700]
```

2026-12-02 626 → 2026-12-31 700（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `74d0fb8e14e2` · [字段定义](../../DATASET.md)*
