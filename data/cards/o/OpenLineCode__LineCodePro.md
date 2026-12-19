# OpenLineCode/LineCodePro

⭐ 122 · Java · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/OpenLineCode/LineCodePro) · 个人维护 · 中文 README

**装进口袋的 Android AI 编程工作台**

以手写 Java 11 构建的 Android AI 编程工作台，将流式对话、项目感知工具、多 Agent 工作流、远程执行、扩展与本地数据管理集成在一个便携界面。模型可检查工作区、提出或应用文件变更、执行获批命令、联网搜索、处理图像，并跨多步工具调用持续工作，完整执行时间线可查看与回审；文件操作生成带回滚的 diff 记录，数据本地存储于 SQLite。默认构建为不含 llama.cpp 原生库的 slim APK，本地 GGUF 模型需通过构建参数另行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 统一流式接口支持 OpenAI Chat Completions、Responses、Anthropic Messages 与本地 GGUF 模型
- 完整工具循环：文件读写编辑、shell 命令、网页搜索、图像理解与生成、无障碍服务操作手机
- 自定义 Agent 委派、SKILL.md 技能包、SkillHub 社区技能与 HTTP MCP 服务器连接
- 文件操作产生带回滚的 diff 记录，工具执行支持自动/确认/只读三种策略

## 适用场景

- 在 Android 手机上通过 SSH 或 Termux 操作远程工作区编写代码
- 用多个 Agent 分步骤完成项目级编码任务并全程回审变更
- 在无云端服务的场景加载本地 GGUF 模型进行对话与代码工作

## 场景标签

`编码 Agent` `多智能体` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L12: **LineCode Pro is an Android AI coding workspace built in hand-written Java 11.** It combines streaming conversatio
> L14: It is not just a chat client. A model can inspect a selected workspace, propose or apply file changes, run approved
> L26: - **Model-independent conversations** — OpenAI-compatible Chat Completions, OpenAI/Codex Responses, Anthropic Messa

## 星数曲线

```mermaid
xychart-beta
    title "OpenLineCode/LineCodePro 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 112 --> 124
    line [113, 114, 115, 117, 118, 119, 120, 119, 120, 122, 123, 122, 121, 122]
```

2026-11-20 113 → 2026-12-19 122（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `23920ed9b6fa` · [字段定义](../../DATASET.md)*
