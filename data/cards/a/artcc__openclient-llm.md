# artcc/openclient-llm

⭐ 49 · Swift · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/artcc/openclient-llm) · [官网](https://www.arturocarreterocalvo.com/openclient-llm) · 个人维护

**苹果生态原生 AI 聊天客户端：本地 MLX/Apple Intelligence 离线或接自建服务器**

用 SwiftUI 编写的 iOS/iPadOS/macOS 原生 LLM 聊天客户端，AGPL v3 开源。支持离线聊天（Apple Intelligence 或下载的 MLX 模型）与连接 LiteLLM、Ollama、LM Studio 等 OpenAI 兼容服务器。功能包括流式 Markdown、多模态附件、语音输入输出、图像生成、MCP 工具、LiteLLM Skills Hub 技能、iCloud 同步、小组件与 Shortcuts 集成。面向拥有 Apple 设备、希望自带服务器或本地推理的用户；无需本产品账号或订阅。构建需 Xcode 26+。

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

- 离线聊天：Apple Intelligence 或 MLX Swift LM 本地推理
- 接入 LiteLLM/Ollama/LM Studio 等 OpenAI 兼容服务器，BYOK
- MCP 工具、function calling、LiteLLM Skills Hub 技能
- iCloud 同步、Shortcuts/小组件/菜单栏等 Apple 生态集成

## 适用场景

- 在 iPhone/iPad/Mac 上不联网与本地模型聊天
- 通过自己的 LiteLLM/Ollama 服务器统一接入多家模型
- 在聊天中调用 MCP 工具审查 GitHub PR 或查询外部服务
- 按对话切换模型并追踪 token 用量与成本

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L2:  OpenClient — Your AI, Your Way. Native AI chat for LiteLLM, Ollama and OpenAI-compatible servers.
> L46: |**On Device**|Chat offline with Apple Intelligence or a downloaded MLX model on a compatible iPhone, iPad, or Mac.
> L14: It works with LiteLLM, Ollama, LM Studio and other OpenAI-compatible servers that provide the endpoints used by you

## 星数曲线

```mermaid
xychart-beta
    title "artcc/openclient-llm 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 50
    line [37, 39, 41, 42, 43, 44, 45, 46, 47, 48, 49, 48, 49, 49]
```

2026-12-04 37 → 2027-01-02 49（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `704e2a8f9cc7` · [字段定义](../../DATASET.md)*
