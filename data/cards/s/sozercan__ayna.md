# sozercan/ayna

⭐ 35 · Swift · MIT · 推送 2026-11-28 · [GitHub](https://github.com/sozercan/ayna) · 个人维护

**Apple 三平台的原生多模型 AI 聊天客户端**

用 SwiftUI 构建的 macOS/iOS/watchOS 聊天客户端，用户配置 OpenAI、Anthropic、Azure OpenAI 或任意 OpenAI 兼容端点后直接对话获取模型输出。关键机制包括：多模型并行流式输出并排对比、MCP 服务器接入外部工具、文件系统与命令工具的权限控制、自然语言记忆管理、API keys 存入 Keychain 且对话加密存储。需 macOS/iOS/watchOS 26.0 及以上；应用未经公证，需手动移除隔离属性。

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

- 多模型并行流式输出，并排对比不同模型回复
- 支持 MCP 工具接入与文件系统/命令工具权限控制
- 可连接本地模型服务器（如 Ollama 自定义端点）与设备端 Apple Intelligence
- API keys 存 Keychain、对话加密存储、无遥测

## 适用场景

- 在 Mac/iPhone/Apple Watch 上与多家 AI 服务对话
- 同时向多个模型发送同一问题并对比回答
- 为 AI 客户端接入 MCP 服务器扩展工具能力
- 连接本地 Ollama 实现离线聊天

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A native agentic AI client for macOS, iOS, and watchOS, built with SwiftUI.
> L17: - 💬 **Fast & Native**: Streaming chat interface tailored for Apple platforms.

## 星数曲线

```mermaid
xychart-beta
    title "sozercan/ayna 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-12-08"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-08 34 → 2026-12-08 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fbcdfcb249eb` · [字段定义](../../DATASET.md)*
