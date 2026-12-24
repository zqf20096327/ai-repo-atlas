# runningpixels/conduit

⭐ 11 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/runningpixels/conduit) · [官网](https://conduitllm.com) · 组织维护

**本地优先的桌面 AI 客户端与 MCP 宿主，自带密钥接入多家模型**

基于 Tauri 2（Rust 核心 + React 界面）的开源桌面应用，用于与大语言模型交互：支持 47 家服务商的自带密钥（BYOK）接入，也可通过 Ollama 或 LM Studio 运行本地模型。数据（对话、文档、生成的应用与幻灯片）存于本地 SQLite，可选静态加密，无账号、无后端、无遥测。功能涵盖 Agent 与浏览器操作、定时工作流、可溯源引用的研究报告、写作、幻灯片编辑、可重算公式的表格、可安装的个人应用，并可通过 MCP 接入外部工具，站点访问需先询问。许可为 AGPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带密钥接入 47 家服务商，支持 Ollama/LM Studio 本地模型
- 数据本地存储于 SQLite，可选静态加密，无账号与遥测
- MCP 连接器接入外部工具，站点访问前先征询用户
- 生成可保存为本地应用/幻灯片/表格的持久产物，支持版本历史与撤销

## 适用场景

- 在本地桌面统一使用多家云模型与本地模型的对话客户端
- 让 Agent 按计划或触发条件运行定时简报与工作流
- 基于自己的文档生成带逐段引用的回答与研究报告
- 通过对话编辑幻灯片和表格并保留可迭代版本

## 场景标签

`工作流自动化` `AI 助手` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L15: Conduit is an open-source desktop app for working with large language models.
> L24: it runs your tests and builds, and can undo what it changed. Connect your tools over MCP: tools
> L29: no backend and no telemetry. Built on Tauri 2 with a Rust core and a React

## 星数曲线

```mermaid
xychart-beta
    title "runningpixels/conduit 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-19 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4745c2e7d734` · [字段定义](../../DATASET.md)*
