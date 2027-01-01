# FlineDev/IntelligenceKit

⭐ 15 · Swift · MIT · 推送 2026-12-08 · [GitHub](https://github.com/FlineDev/IntelligenceKit) · 个人维护

**为 Swift 开发者封装 OpenAI API（含 GPT-5）的统一库**

一个 Swift Package，封装 OpenAI API 调用，支持 GPT-5/GPT-5-mini/GPT-5-nano 及 GPT-4.1、o3、o4-mini 等旧模型。提供多档推理努力级别、Responses API、JSON Schema 结构化输出解析、多轮对话状态管理、DALL-E 3 图像生成，以及基于 ErrorKit 的类型化错误与本地化消息和内置 token 成本追踪。运行于 iOS 18+/macOS 15+ 等 Apple 平台，并支持 Linux 服务端部署，从作者的多个独立 App 中抽取而来。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 GPT-5 系列模型与多档 reasoning effort 级别
- JSON Schema 结构化响应解析与多轮对话状态管理
- 内置 token 用量与成本追踪
- 类型化 throws 错误处理并集成 ErrorKit 本地化消息

## 适用场景

- 在 iOS/macOS 应用中接入 OpenAI API 做文本生成
- 为 Swift 服务端（Linux）项目添加 GPT 调用能力
- 用 JSON Schema 从模型输出中提取结构化数据
- 跟踪并优化应用内 LLM 调用成本

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Unified Swift package for OpenAI API integration with GPT-5 support and advanced reasoning capabilities.
> L28: let openAI = OpenAI(apiKey: "your-key")

## 星数曲线

```mermaid
xychart-beta
    title "FlineDev/IntelligenceKit 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bba0514f10f3` · [字段定义](../../DATASET.md)*
