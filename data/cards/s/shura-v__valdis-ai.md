# shura-v/valdis-ai

⭐ 19 · Swift · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/shura-v/valdis-ai) · [官网](https://valdis.app) · 个人维护

**macOS/iOS 本地优先 AI 陪伴应用：3D 头像与端侧语音对话**

以 Swift 6/SwiftUI 编写的本地优先 AI 伴侣应用，覆盖 macOS、iOS 与 iPadOS，通过 RealityKit 提供 3D 头像与唇形同步，语音链路采用 WhisperKit 端侧语音识别与 TTSKit 语音合成。LLM 后端支持 Apple Foundation Models 离线端侧推理，并可通过 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages 标准接口接入本地或云端模型；macOS 内置 Vapor REST + WebSocket 服务器供 iPhone/iPad 在局域网或 Tailscale 下同步并共用 Mac 本地模型。无遥测，源码以 AGPL-3.0 发布，App Store 提供成品应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Apple Foundation Models 离线端侧推理及 OpenAI/Anthropic 兼容 HTTP 接口
- WhisperKit/TTSKit 端侧语音转文字与合成，配合 RealityKit 3D 头像唇形同步
- macOS 内置 Vapor 服务器供 iOS/iPad 客户端局域网同步
- MCP 工具服务器接入，OAuth 凭据存于 Keychain

## 适用场景

- 在 Mac 上与 3D 语音头像 AI 伴侣对话
- iPhone/iPad 通过局域网复用 Mac 的本地模型
- 不依赖云端的离线语音 AI 对话

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Native local-first AI companion for macOS , iOS , and iPadOS .
> L24: - **Flexible LLM backends:** Apple Foundation Models (offline on-device) plus any local or cloud HTTP LLM via stand

## 星数曲线

```mermaid
xychart-beta
    title "shura-v/valdis-ai 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 11 --> 20
    line [12, 14, 19, 19]
```

2026-12-06 12 → 2026-12-11 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e1ca671278fd` · [字段定义](../../DATASET.md)*
