# ThinkOffApp/tensorfold-iphone

⭐ 441 · Swift · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护

**在 8GB iPhone 上离线语音文字聊天的本地 LLM 应用**

iOS 应用，通过 TensorFold Metal 引擎在手机本地运行 Qwen4-35B-A3B 等五个模型，提供离线文字与语音聊天、图片问答、Canvas 网页生成、日历等工具调用。语音链路使用 Apple 端侧 SFSpeechRecognizer 与 AVSpeechSynthesizer，全程无云端调用；模型文件经 SHA-256 校验，支持 Wi-Fi 后台下载或 USB 拷贝。Qwen4 完整速度需付费开发者账号的内存提升 entitlement，Qwen4 模型约占 47 GB 存储，App 本体为 AGPL-3.0，引擎为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone 8GB 内存上离线运行 Qwen4-35B-A3B（flash 流式专家缓存机制）
- 端侧语音对话：识别与合成均在本地，无网络调用
- 五个内置模型可选，SHA-256 校验、可断点续传下载
- Qwen4 支持图片问答、Canvas、工具调用

## 适用场景

- 飞行模式下免提语音对话
- 本地运行大模型生成代码与网页
- 无网络环境下的手机端离线问答

## 场景标签

`AI 助手` `聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on iPhone. Choose from five AI models, up to Qwen4-35B, all running on the phone
> L64: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you
> L132: - **iPhone** with 8 GB RAM, and free storage for the model you choose: from 3.5 GB, and for Qwen4 about 47 GB plus

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 80 --> 473
    line [112, 197, 305, 356, 390, 414, 424, 432, 433, 438, 441]
```

2026-12-10 112 → 2026-12-22 441（+329）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `44b2a2404fb9` · [字段定义](../../DATASET.md)*
