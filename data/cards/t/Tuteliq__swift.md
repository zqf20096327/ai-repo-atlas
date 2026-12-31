# Tuteliq/swift

⭐ 18 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Tuteliq/swift) · [官网](https://tuteliq.ai) · 组织维护

**为 Apple 平台开发者提供儿童安全 AI 检测 API 的 Swift SDK**

Tuteliq API 的官方 Swift 原生客户端，覆盖 iOS/macOS/tvOS/watchOS/visionOS。调用远端 API 完成文本、语音、图像、视频、文档中的欺凌、诱导（grooming）、自伤、欺诈等危害检测，以及 AI 生成内容识别与年龄/身份验证会话。SDK 本身无第三方依赖，提供 async/await 接口、Codable 模型、Keychain 密钥存储、自动重试与分级处置建议（recommendedAction）。检测能力由服务端执行，需 API key 与账号配额。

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

- 多模态危害检测：文本/语音/图像/视频/PDF 中的欺凌、grooming、自伤、欺诈等类别
- 多轮对话风险（trajectoryRisk）与 AI 生成/深度伪造内容检测
- 年龄与身份验证会话，另提供含 NFC 芯片读取的 SwiftUI 原式验证包
- Keychain 密钥存储、指数退避重试、typed errors、verdictOnly 快速模式

## 适用场景

- 在面向未成年人的聊天/社区 App 中检测欺凌与诱导信息
- 接入年龄与身份验证流程满足未成年人合规要求
- 对用户上传的图片、视频、文档做内容安全审核
- 标记内容接入人工审核与 webhook 自动化处置流程

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Official Swift SDK for the Tuteliq API
> L20: Tuteliq detects grooming, bullying, self-harm, fraud, radicalisation and other harms in text, voice, images, video 
> L32: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Tuteliq/swift 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-02 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `50f2f93f4023` · [字段定义](../../DATASET.md)*
