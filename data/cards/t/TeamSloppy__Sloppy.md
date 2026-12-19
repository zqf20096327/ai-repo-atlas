# TeamSloppy/Sloppy

⭐ 33 · Swift · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/TeamSloppy/Sloppy) · [官网](https://sloppy.team) · 组织维护

**面向运营者的多智能体运行时：编排、持久化与可视化 AI 工作流**

以 Swift 6 编写的多智能体控制平面，提供规则化路由、Channel/Branch/Worker 执行模型、SQLite 持久化、模型与网关插件系统、终端 UI 及 React Dashboard。支持 Telegram/Discord 渠道接入、MCP 服务器连接与 ACP 代理委托，无需 API key 即可运行核心。macOS/Linux/Windows 提供安装脚本，另含 iOS/macOS 原生客户端。商业许可（Sloppy Enterprise）针对 SSO、审计导出等需求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则化路由与 Channel/Branch/Worker 运行时，执行过程可审计、可恢复
- AnyLanguageModel 桥接 OpenAI 与 Ollama 等提供商，插件化扩展
- SQLite 持久化 channels/tasks/events/artifacts/bulletins，含压缩与周期性记忆摘要
- 支持 MCP 外部工具接入与 ACP 编码代理委托

## 适用场景

- 将多个 AI 代理（Claude、Codex、Cursor、OpenClaw）统一到一个控制平面观察运行状态
- 让自动化工作流 24/7 持续运行，同时保留人工审计与干预入口
- 通过手机/桌面/Telegram/Discord 管理同一套代理运行时
- 从零搭建本地优先的代理工作流，无需大型分布式系统

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: Sloppy is a multi-agent runtime for building operator-visible AI workflows in Swift 6 on macOS, Linux, and Windows.
> L58: Sloppy is a control plane for AI agents and tool-driven workflows.
> L83: |🤖 `AnyLanguageModel` bridge|Connects providers such as OpenAI and Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "TeamSloppy/Sloppy 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-03", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 27 --> 34
    line [28, 29, 31, 32, 33, 33]
```

2026-11-20 28 → 2026-12-19 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3716e5bef19f` · [字段定义](../../DATASET.md)*
