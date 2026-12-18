# artcc/openclient-llm

⭐ 44 · Swift · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/artcc/openclient-llm) · [官网](https://www.arturocarreterocalvo.com/openclient-llm) · 个人维护

**面向自带服务器的 iOS/iPadOS/macOS 原生 LLM 聊天客户端**

SwiftUI 编写的原生 Apple 平台 LLM 客户端，直接连接用户自配置的 OpenAI 兼容服务器（LiteLLM、Ollama 或其他），无托管代理与订阅。提供流式 Markdown 聊天、图片/PDF 多模态输入、语音转文字与文字转语音、图像生成、函数调用与 MCP 工具、iCloud 同步、Shortcuts/小组件/菜单栏等系统集成。AGPL v3.0 开源，也可经 App Store/TestFlight 获取。运行需 Xcode 26+ 与 iOS/macOS 26+，并依赖用户已运行的 LLM 服务器。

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

- 连接 LiteLLM、Ollama 及 OpenAI 兼容服务器，BYOK 无托管代理
- 函数调用与 MCP 工具（经 LiteLLM 后端配置）
- iCloud 同步、Shortcuts、小组件、Control Center、macOS 菜单栏
- 对话分支、私有会话、记忆与提示模板库

## 适用场景

- 用本地或自托管 LLM 服务器在 iPhone/iPad/Mac 上聊天
- 通过 LiteLLM 统一端点混合使用本地与云端模型
- 在聊天中调用 MCP 服务器连接 GitHub、文件系统等外部服务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: OpenClient connects directly to the AI server you configure, without an OpenClient-hosted proxy or subscription.
> L13: It works with LiteLLM, Ollama, and OpenAI-compatible servers that provide the endpoints used by your selected featu
> L40: |**Tools and agents**|Use server-configured web search, function calling, and MCP tools exposed through LiteLLM.|

## 星数曲线

```mermaid
xychart-beta
    title "artcc/openclient-llm 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 36 --> 45
    line [37, 39, 41, 42, 43, 44]
```

2026-11-19 37 → 2026-12-18 44（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `39c8fde9a3fd` · [字段定义](../../DATASET.md)*
