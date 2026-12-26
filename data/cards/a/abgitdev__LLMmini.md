# abgitdev/LLMmini

⭐ 3 · Swift · MIT · 推送 2026-12-07 · [GitHub](https://github.com/abgitdev/LLMmini) · 个人维护

**在 Apple Silicon Mac 上本地运行大模型的聊天/Agent 原生应用**

macOS 原生 Swift/SwiftUI 应用，内置 MLX 与 llama.cpp 双引擎，无需启动本地服务器或云端服务，模型与数据均留在本机。提供六种模式：Chat、Agent（项目文件夹内读写文件、跑命令、带检查点与暂停续跑）、Computer Use（经辅助功能控制单个应用）、Council（专家/批评者/主持三阶段）、Compare（双模型并排对比）、Documents（本地索引并引用来源）。支持 MCP over stdio、6 个内置技能、定时任务，19 种界面语言。应用 ad-hoc 签名，首次启动需手动放行；模型需自行从 Hugging Face 下载后添加文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MLX 与 llama.cpp 引擎，GGUF 与 MLX 模型直接在应用内运行
- 六种模式：Chat/Agent/Computer/Council/Compare/Documents
- Agent 具备计划、工具调用、文件检查点、暂停续跑与无进展停止机制
- 支持 MCP over stdio 与 SKILL.md 格式的自定义技能

## 适用场景

- 在 Mac 上离线私密地与本地大模型对话
- 让 Agent 在项目文件夹里读写代码并运行命令
- 用 Documents 模式对本地 PDF/Word 文件提问并核对引用
- 双模型并排对比挑选合适的本地模型

## 场景标签

`聊天机器人` `编码 Agent` `GUI 自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L26:  Local language models on your Mac: chat, agent and computer use, in one native app.
> L34: LLMmini is a Mac app for running large language models on your own computer. It
> L38: - **The models run inside the app.** MLX models run on Apple's MLX and GGUF

## 星数曲线

```mermaid
xychart-beta
    title "abgitdev/LLMmini 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dc63f8693f65` · [字段定义](../../DATASET.md)*
