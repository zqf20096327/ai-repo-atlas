# merlinwarage/LlamaC

⭐ 28 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/merlinwarage/LlamaC) · [官网](https://merlinw.org) · 个人维护

**Windows 本地 LLM 聊天客户端：纯 C 单 exe 便携运行**

纯 C 编写的 Windows 10/11 聊天应用，单 exe 便携运行，无安装器和运行时依赖，内存占用约 4 MB。为 llama-server 设计，也可连接 Ollama、Strata 及 OpenAI 兼容云端 API（OpenAI、Gemini、Claude、OpenRouter）。功能覆盖流式对话、文件/图片附件、回复内图表、本地文档检索、长期记忆、Agent 文件操作（带备份与撤销）、MCP 服务器与 Agent Skills、选中文本快捷操作及发送前敏感信息提示与掩码。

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

- 单 exe 便携运行，无依赖，内存占用约 4 MB
- 支持 llama.cpp、Ollama、Strata 与 OpenAI 兼容云 API 多后端
- Agent 功能：文件夹读写、命令执行、变更备份与撤销、MCP 与 Agent Skills
- 发送前检测敏感信息并支持掩码（IBAN、邮箱、API key 等）

## 适用场景

- 在 Windows 上通过图形界面使用本地 llama-server 或 Ollama 模型
- 让模型在自己指定的文件夹内读写文件并执行命令
- 对选中文本进行翻译、纠错或总结
- 连接多个云端 API 并管理按地址保存的 API key

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A small, fast Windows chat app for local AI models, written in pure C.**
> L5: LlamaC is one portable `.exe`: no installer, no runtime, no built-in browser, and about 4 MB of memory. It is made f
> L76: 3. Run `llamac.exe`, open **Settings** (the cog at the top right), and enter the server address, for example `http:

## 星数曲线

```mermaid
xychart-beta
    title "merlinwarage/LlamaC 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 23
    line [14, 16, 18, 17, 18, 19, 20, 21, 22, 22]
```

2026-12-16 14 → 2027-01-02 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `140ffbd81f80` · [字段定义](../../DATASET.md)*
