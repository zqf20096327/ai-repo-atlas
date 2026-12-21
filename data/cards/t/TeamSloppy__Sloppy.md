# TeamSloppy/Sloppy

⭐ 33 · Swift · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/TeamSloppy/Sloppy) · [官网](https://sloppy.team) · 组织维护

**给需要可视化编排 AI agent 的团队的多 agent 运行时**

Swift 6 编写的多 agent 运行时与控制平面，覆盖 macOS/Linux/Windows。核心包含规则路由编排、Channel/Branch/Worker 执行模型、SQLite 持久化、模型/工具插件系统、终端 UI 与 React 仪表盘。通过 AnyLanguageModel 桥接 OpenAI、Ollama 等提供方，内置 Telegram/Discord 通道，支持 MCP 服务器接入与 ACP agent 委托，可本地运行无需 API key。社区版 AGPL，企业版提供 SSO/审计导出等。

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

- Channel/Branch/Worker 运行时与确定性规则路由
- SQLite 持久化 channels/tasks/events/artifacts 与 Visor 记忆摘要
- 插件系统扩展模型、工具、内存与网关；AnyLanguageModel 桥接 OpenAI/Ollama
- 内置 Telegram/Discord 通道、终端 UI、Web 仪表盘与移动客户端

## 适用场景

- 从桌面、手机、Telegram/Discord 统一管理多个自主运行的 agent
- 为长时间运行的自动化工作流提供可审计、可恢复的执行状态
- 无需 API key 地在本地运行核心与本地模型集成

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Sloppy is a multi-agent runtime for building operator-visible AI workflows in Swift 6 on macOS, Linux, and Windows.
> L76: Sloppy is a control plane for AI agents and tool-driven workflows.
> L101: |🤖 `AnyLanguageModel` bridge|Connects providers such as OpenAI and Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "TeamSloppy/Sloppy 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 27 --> 34
    line [28, 29, 31, 32, 33, 33]
```

2026-11-22 28 → 2026-12-21 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `50a91382c909` · [字段定义](../../DATASET.md)*
