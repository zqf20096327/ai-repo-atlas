# citizenhicks/mobius

⭐ 700 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/citizenhicks/mobius) · [官网](https://mobius.thinkingsand.dev) · 个人维护

**面向嵌入式 agent 的 Rust 运行时与自托管网关**

前端中立的 Rust 框架与开源运行时，用于在嵌入式环境运行 agent。组成包括核心 mobius crate、自托管网关、终端 CLI 与原生 macOS 应用；网关管理工作区、沙箱工具、provider 密钥与会话，shell 命令默认在 Seatbelt（macOS）或 Bubblewrap（Linux）沙箱中执行。提供 Bots（可复用 agent 配置）、持久会话、定时任务与子代理；支持通过 cargo 将核心 crate 嵌入自建 agent，附 Terminal-Bench 4.0 上与 Codex CLI 的对比基准。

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

- 核心 mobius crate 可嵌入 Rust 工程，经 protocol::Op/Event 流驱动会话
- 自托管网关拥有工作区、沙箱工具、provider 密钥与 agent 会话
- 默认沙箱：macOS Seatbelt / Linux Bubblewrap，不可用时失败关闭
- Bots、chats、routines 与有界子代理机制

## 适用场景

- 在本地 Mac/Linux 自托管 agent 网关并跨设备配对使用
- 以 Rust crate 形式在自己的应用中嵌入 agent 运行时
- 在终端里通过 CLI 客户端运行 agent 会话与定时任务
- 连接 OpenAI 兼容或多种云端模型 provider 进行开发

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source runtime for embedded agents.
> L6:  A Rust framework, a self-hosted gateway, a terminal client, and a native macOS app.
> L66: Build your own agent or frontend directly on the core `mobius` crate:

## 星数曲线

```mermaid
xychart-beta
    title "citizenhicks/mobius 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2027-01-01"]
    y-axis "stars" 608 --> 713
    line [624, 622, 620, 619, 616, 704, 705, 704, 702, 701, 700, 701, 700, 700]
```

2026-12-03 624 → 2027-01-01 700（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6cf12030248d` · [字段定义](../../DATASET.md)*
