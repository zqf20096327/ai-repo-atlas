# merlinwarage/LlamaC

⭐ 21 · C · MIT · 推送 2026-12-27 · [GitHub](https://github.com/merlinwarage/LlamaC) · [官网](https://merlinw.org) · 个人维护

**Windows 本地 LLM 纯 C 聊天客户端，免安装免运行时**

LlamaC 是用纯 C 编写的 Windows 10/11 本地 AI 聊天应用，以单个便携 exe 分发，无安装器、无运行时依赖、约 4 MB 内存占用。为 llama.cpp 的 llama-server 设计，同时支持 Ollama、Strata 与 OpenAI 兼容云 API（OpenAI/Gemini/Claude/OpenRouter 等）。功能覆盖流式对话、附件与图表渲染、Agent 文件操作与命令执行（变更需确认）、MCP 与 Agent Skills、长期记忆、本地文档检索及面向小模型的上下文管理。token 着色、KV 缓存等部分功能仅在 llama.cpp 后端可用。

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

- 单文件便携 exe，无依赖，约 4 MB 内存
- 支持 llama.cpp/Ollama/Strata 与 OpenAI 兼容云 API 后端
- Agent 工具：文件读写、命令执行、MCP、子 agent 与自检
- 本地文档检索（RAG），扫描 PDF 用 Windows 内置 OCR 读取

## 适用场景

- 在本机用 llama-server 或 Ollama 跑模型做日常对话
- 让模型在指定文件夹内读改文件、运行命令的 agent 任务
- 任意程序中用热键呼出面板翻译/摘要/回答选中文本
- 接入 OpenAI/Gemini/Claude 等云 API 聊天，含敏感信息发送前检查

## 场景标签

`聊天机器人` `编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L3: **A small, fast Windows chat app for local AI models, written in pure C.**
> L5: LlamaC is one portable `.exe`: no installer, no runtime, no built-in browser, and about 4 MB of memory. It is made f
> L71: 2. Start `llama-server`. Add `--jinja` so the model can use tools:

## 星数曲线

```mermaid
xychart-beta
    title "merlinwarage/LlamaC 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 13 --> 22
    line [14, 16, 18, 17, 18, 19, 20, 21, 21]
```

2026-12-16 14 → 2026-12-28 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `82eb5b918fd2` · [字段定义](../../DATASET.md)*
