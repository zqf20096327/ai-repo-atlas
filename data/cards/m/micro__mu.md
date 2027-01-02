# micro/mu

⭐ 448 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**自托管的个人 AI 工作台：对话即可让 agent 完成任务并生成应用**

Mu 是一个以 Go 单二进制分发的自托管工作区：用户按 @ 唤起内置助手 Micro，用自然语言描述需求，由 agent 在后台执行任务并产出应用/简报等结果，结果呈现在 Inbox、Work 与 Apps 中。核心模块包括 Chat、Feed、Studio（应用构建与 agent/工作流调度）、Services（日历/笔记/搜索等工具接入，支持 MCP）。核心服务可不接模型运行；应用发布需经项目式审核流程。以 GNU AGPL v3 开源，并提供商业许可与支持选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 @ 打开对话，自然语言描述需求并由 agent 后台执行
- Studio 支持描述式创建应用、创建 agent 与调度工作流
- 单个 Go 二进制运行服务器、Web 工作区与 CLI
- Services 提供日历/笔记/搜索等工具，并可通过 MCP 接入其他助手

## 适用场景

- 在本地或自有服务器上托管个人 AI 助手与应用
- 用自然语言让 agent 生成小工具并一键分享
- 把日历、笔记、搜索等工具授权给 agent 自动执行任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Mu is a personal workspace where AI agents do work for you. Press **@** to open a conversation with Micro, the buil
> L22: - **Self-hosting** — Run the server, web workspace and CLI from one Go binary with a local or hosted model.
> L37: curl -fsSL https://raw.githubusercontent.com/micro/mu/main/install.sh | sh

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 443 --> 449
    line [444, 445, 446, 447, 448, 448]
```

2026-12-16 444 → 2027-01-02 448（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5f14569b70fe` · [字段定义](../../DATASET.md)*
