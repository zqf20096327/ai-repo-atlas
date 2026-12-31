# ignaschwartz-lgtm/23-uncensored-local-ai-platform

⭐ 3 · Swift · MIT · 推送 2026-11-15 · [GitHub](https://github.com/ignaschwartz-lgtm/23-uncensored-local-ai-platform) · 个人维护

**让本地 LLM 在 Mac 上执行任务的桌面 AI 助手**

一个 MIT 许可的原生 macOS 应用（Swift/SwiftUI，约 14,000 行），用户可在应用内从 Hugging Face 下载 GGUF 模型（含 uncensored/abliterated）本地运行，并通过 Ollama 调用。与纯聊天窗口不同，它为模型提供文件整理、Chrome 浏览、代码编写与沙箱运行、语音输入输出等工具，支持定时运行的 agent、MCP 插件扩展，并对删除、下载、发送等风险操作要求用户确认。要求 Apple silicon Mac 与 macOS 26+，16 GB 内存推荐。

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

- 应用内下载 Hugging Face 模型并预检内存/磁盘/速度适配性
- 提供文件、Chrome、代码、定时 agent 等工具集，支持 MCP 插件
- 风险操作审批、沙箱执行、撤销与活动日志的安全机制
- whisper.cpp 与 Kokoro 提供本地语音输入输出

## 适用场景

- 让本地模型自动整理下载文件夹等文件任务
- 通过自然语音与本地 AI 对话
- 在断网/隐私要求下运行不受审查的开源模型
- 用 MCP 插件扩展 AI 的可用工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: Most local AI apps are a chat window. 23 is an assistant with hands:
> L34: - **Any model, your rules.** Download models from Hugging Face inside the app. Before you download, 23 checks wheth
> L122: - **Ollama** for the model, with tool calling and a 16k context. A meter in each chat shows how full it is, and yo


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `94e906c98cdd` · [字段定义](../../DATASET.md)*
