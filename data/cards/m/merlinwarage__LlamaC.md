# merlinwarage/LlamaC

⭐ 19 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/merlinwarage/LlamaC) · [官网](https://merlinw.org) · 个人维护

**Windows 本地模型聊天客户端：纯 C 单文件 exe 接入 llama-server**

面向 Windows 10/11 的本地 AI 聊天客户端，用纯 C 编写，无安装器、无运行时依赖、内存约 4 MB。默认对接 llama.cpp 的 llama-server，也可切换到 Ollama 或 OpenAI 兼容云端 API（OpenAI/Gemini/Claude/OpenRouter 等）。提供流式回复、多模态附件、Agent 文件读写与命令执行（变更前确认+备份）、MCP 服务器、Agent Skills、长期记忆、文件夹检索增强，以及针对小型本地模型的上下文管理与工具集裁剪。部分采样与缓存功能依赖 llama.cpp，云端连接时不可用。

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

- 单文件便携 exe，无依赖，约 4 MB 内存
- Agent 工具：文件读写/搜索/命令执行，变更需确认且有备份与 diff 展示
- 支持 MCP 服务器、Agent Skills 与 AGENTS.md 规则文件
- 多 Provider 切换：llama.cpp、Ollama、OpenAI 兼容云 API，API key 按地址加密保存

## 适用场景

- 在本地用 llama-server 跑模型并做日常对话
- 让模型在指定文件夹内读写文件、运行命令完成编码任务
- 为小型本地模型裁剪工具集与上下文以提升可用性
- 通过 OpenAI 兼容地址接入云 API 聊天

## 场景标签

`Agent 记忆` `RAG` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A small, fast Windows chat app for local AI models, written in pure C.**
> L5: LlamaC is one portable `.exe`: no installer, no runtime, no built-in browser, and about 4 MB of memory. It is made f
> L63: 3. Run `llamac.exe`, open **Settings** (the cog at the top right), and enter the server address, for example `http:

## 星数曲线

```mermaid
xychart-beta
    title "merlinwarage/LlamaC 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 13 --> 20
    line [14, 16, 18, 17, 18, 19]
```

2026-12-16 14 → 2026-12-21 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `16d2782c6507` · [字段定义](../../DATASET.md)*
