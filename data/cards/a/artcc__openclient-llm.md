# artcc/openclient-llm

⭐ 45 · Swift · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/artcc/openclient-llm) · [官网](https://www.arturocarreterocalvo.com/openclient-llm) · 个人维护

**iOS/iPadOS/macOS 原生 AI 聊天客户端：本地离线或连自建服务器**

用 SwiftUI 构建的 Apple 平台原生 LLM 聊天客户端。可离线使用 Apple Intelligence 或下载的 MLX 模型在设备上对话，也可连接 LiteLLM、Ollama、LM Studio 等 OpenAI 兼容服务器。功能包括流式 Markdown、多模态附件（图片/PDF）、语音输入输出、图像生成、function calling 与 MCP 工具、iCloud 同步、快捷指令与桌面小组件。需 Xcode 26+ 构建，离线对话需支持 Apple silicon 的设备。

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

- 设备端离线对话：Apple Intelligence 或 MLX 本地模型
- 连接 LiteLLM/Ollama/LM Studio 等 OpenAI 兼容服务器
- MCP 工具接入与 agentic function-calling 循环
- iCloud 同步、Shortcuts、小组件与 macOS 菜单栏入口

## 适用场景

- 在 iPhone/iPad/Mac 上不联网使用本地模型聊天
- 通过自建 LiteLLM 代理统一接入本地与云端模型
- 在聊天中调用 MCP 服务器连接 GitHub、文件系统等外部服务

## 场景标签

`聊天机器人` `图像生成` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L2:  OpenClient — Your AI, Your Way. Native AI chat for LiteLLM, Ollama and OpenAI-compatible servers.
> L41: |**On Device**|Chat offline with Apple Intelligence or a downloaded MLX model on a compatible iPhone, iPad, or Mac.
> L42: |**Your server**|Connect to LiteLLM, Ollama, or another server that implements the OpenAI-compatible endpoints you 

## 星数曲线

```mermaid
xychart-beta
    title "artcc/openclient-llm 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 36 --> 46
    line [37, 39, 41, 42, 43, 44, 45, 45]
```

2026-11-23 37 → 2026-12-22 45（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d67a8abe255e` · [字段定义](../../DATASET.md)*
