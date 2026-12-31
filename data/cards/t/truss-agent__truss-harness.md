# truss-agent/truss-harness

⭐ 12 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/truss-agent/truss-harness) · [官网](https://truss-agent.com) · 组织维护

**本地/云端模型皆可接入的编码 Agent 运行时平台**

Truss 是一个本地优先、provider 中立的编码 Agent 平台，通过统一的模型配置、工具、权限策略与工作区状态，向 CLI、终端 TUI、Neovim、VS Code 扩展、桌面应用及 Android 端 Truss Go 六种客户端提供一致的 Agent 体验。支持 Chat/Plan/Edit 三种模式与逐级工具审批，Profile 机制可为任务绑定不同 provider 与模型；工作区配置采用 trust 机制防止不可信仓库篡改端点或权限；可加载本地 MCP 服务器与 SKILL.md 技能包（内置 Superpowers）。CLI/TUI/Neovim 需 Node.js 22.15.1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一工具与权限体系覆盖 CLI/TUI/Neovim/VS Code/桌面/移动六种客户端
- Chat/Plan/Edit 三种模式加独立工具权限（Ask/只读自动/全部自动）
- 本地优先：自动探测 Ollama/LM Studio/llama.cpp 等本地端点，无托管控制平面
- 工作区配置 trust 机制与 MCP 只读策略、符号链接路径校验等安全设计

## 适用场景

- 用本地模型在不上传代码的前提下运行编码 Agent
- 在多个编辑器/终端间共享同一套模型配置与工作区记忆
- 为不同任务配置不同模型与权限策略的独立 Agent Profile
- 通过 MCP 服务器与技能包扩展 Agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Truss is a local-first, provider-neutral coding-agent platform. Use the same
> L91: 1. Start a compatible model server. Ollama is the simplest option; LM Studio,
> L42: Neovim service require Node.js 22.15.1 or newer; Node 24 LTS is recommended.

## 星数曲线

```mermaid
xychart-beta
    title "truss-agent/truss-harness 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-02 12 → 2026-12-31 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4256f8de8a9f` · [字段定义](../../DATASET.md)*
