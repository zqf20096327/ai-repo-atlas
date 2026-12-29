# artcc/openclient-llm

⭐ 48 · Swift · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/artcc/openclient-llm) · [官网](https://www.arturocarreterocalvo.com/openclient-llm) · 个人维护

**苹果平台原生 AI 聊天客户端：本地离线或自建服务器运行 LLM**

用 SwiftUI 编写的 iOS/iPadOS/macOS 原生 AI 聊天客户端，无需账号或订阅。支持两条路径：在 Apple silicon 设备上通过 Apple Intelligence 或下载的 MLX 模型离线对话；或连接 LiteLLM、Ollama、LM Studio 等 OpenAI 兼容服务器。功能覆盖流式 Markdown 输出、图片/PDF 多模态附件、语音输入输出、图像生成、function calling 与 MCP 工具、记忆与提示词模板、iCloud 同步、Shortcuts/小组件集成。采用 GNU AGPL v3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Apple Intelligence 或 MLX 模型在设备上离线对话
- 连接 LiteLLM、Ollama、LM Studio 等 OpenAI 兼容服务器
- MCP 工具接入 GitHub、文件系统、数据库等外部服务
- 流式输出、多模态附件、语音、图像生成与 agentic 工具调用循环

## 适用场景

- 在 iPhone/iPad/Mac 上离线使用本地模型聊天
- 通过自建 LiteLLM/Ollama 服务器接入自有模型
- 在聊天中调用 MCP 工具审查 GitHub PR 或查询数据库
- 按 BYOK 方式自选后端并跟踪 token 用量与成本

## 场景标签

`聊天机器人` `AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L10: OpenClient lets you chat offline on a compatible device or connect directly to your AI server. No OpenClient accoun
> L47: |**Your server**|Connect to LiteLLM, Ollama, or another server that implements the OpenAI-compatible endpoints you 
> L110: |MLX Swift LM|Local inference with downloadable models|

## 星数曲线

```mermaid
xychart-beta
    title "artcc/openclient-llm 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 36 --> 50
    line [37, 39, 41, 42, 43, 44, 45, 46, 47, 48, 49, 48, 48]
```

2026-11-30 37 → 2026-12-29 48（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `93a8153d373d` · [字段定义](../../DATASET.md)*
