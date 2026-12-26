# metaspartan/cybara

⭐ 45 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/metaspartan/cybara) · [官网](https://cybara.ai) · 个人维护

**自托管的 agent 运行时与工作台：统一管理编码/研究/自动化智能体**

基于 Bun 网关的自托管 agent 工作区，运行持久化、可使用工具的 agent，会话、活动、计划与工件在 Web/Tauri、macOS 原生、CLI/TUI、移动端与消息渠道间保持一致。支持托管/OAuth/本地模型接入、按用量感知的账号池路由、插件/skills/MCP 扩展，提供审批、沙箱、钱包与网关策略等运维控制，并可在 Lab 中将运行轨迹转为可回放的评测与训练数据。面向需要运维级控制的 agent 使用者与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Bun 网关统一多端（Web/Tauri、macOS 原生、CLI/TUI、移动端、消息渠道）会话
- 7 类 agent 类型与子 agent 生成、工具配置、MCP host/client 支持
- 文件/进程/浏览器/内存/LSP/媒体/编排等工具类别与 tool profile 权限边界
- 可回放轨迹、基准评测与训练数据导出（Lab）；加密钱包支持 ETH/BTC/SOL

## 适用场景

- 自托管运行编码与研究 agent，统一管理会话与工具权限
- 通过 Telegram/Discord 等消息渠道接入 agent
- 将实际 agent 运行轨迹导出为评测基准或训练数据

## 场景标签

`GUI 自动化` `编码 Agent` `模型评测` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A self-hosted agent workspace for coding, research, automation, and operations across desktop, terminal, mobile, an
> L7:  Cybara runs persistent, tool-using agents through one Bun gateway and keeps sessions, live activity,
> L65: Cybara is one operator-controlled runtime for:

## 星数曲线

```mermaid
xychart-beta
    title "metaspartan/cybara 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-26"]
    y-axis "stars" 39 --> 46
    line [40, 41, 42, 43, 44, 45, 45]
```

2026-11-27 40 → 2026-12-26 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cb1b3b7249bd` · [字段定义](../../DATASET.md)*
