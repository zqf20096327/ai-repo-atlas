# merlinwarage/LlamaC

⭐ 20 · C · MIT · 推送 2026-12-22 · [GitHub](https://github.com/merlinwarage/LlamaC) · [官网](https://merlinw.org) · 个人维护

**Windows 本地 LLM 聊天客户端，纯 C 单文件便携 exe**

用纯 C 编写的 Windows 10/11 本地模型聊天应用，单个约 4MB 的便携 exe，无安装器、无运行时依赖。为 llama.cpp 的 llama-server 设计，同时支持 Ollama 与 OpenAI 兼容云 API（OpenAI/Gemini/Claude/OpenRouter 等）。功能覆盖流式回答、多格式文件拖放附件、回复内图表绘制、文件读写与命令执行的工具调用（变更前需确认并备份）、MCP 与 Agent Skills、辅助 agent、长期记忆与文件夹文档检索，并针对小型本地模型提供上下文自动管理与工具集控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件便携 exe，零依赖，内存约 4MB
- 工具调用含读写文件、执行命令、diff 预览与逐次确认/备份
- 支持 MCP servers、Agent Skills 与辅助 agent（review/check/research）
- 针对小型本地模型：上下文自动压缩仪表、按任务分组的工具集

## 适用场景

- 在 Windows 上连接 llama-server 本地运行模型聊天
- 让模型在指定文件夹内读改代码并先确认每处变更
- 通过 OpenAI 兼容接口接入多家云端模型并在一个客户端切换

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A small, fast Windows chat app for local AI models, written in pure C.**
> L5: LlamaC is one portable `.exe`: no installer, no runtime, no built-in browser, and about 4 MB of memory. It is made f
> L34: - The model can read, search, edit and create files in a folder you choose, and run commands. Every change asks you

## 星数曲线

```mermaid
xychart-beta
    title "merlinwarage/LlamaC 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 13 --> 21
    line [14, 16, 18, 17, 18, 19, 20, 20]
```

2026-12-16 14 → 2026-12-25 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a53e21e8ba32` · [字段定义](../../DATASET.md)*
