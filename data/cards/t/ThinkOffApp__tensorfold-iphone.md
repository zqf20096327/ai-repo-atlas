# ThinkOffApp/tensorfold-iphone

⭐ 454 · Swift · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护

**在 8 GB iPhone 上离线运行 35B 模型的语音/文字聊天应用**

iOS 应用，无需服务器与云端调用：本地运行 Qwen4-35B-A3B 等 5 个模型（3.5–47 GB 下载），支持离线文字与语音聊天、图片问答、Canvas 网页/游戏生成、日历/提醒/笔记工具调用，以及可选的 Gmail/Drive/Slack 桥接。语音管线基于 Apple 端侧 SFSpeechRecognizer 与 AVSpeechSynthesizer；引擎将激活的 MoE 专家从闪存流式载入受限专家缓存。模型文件经 SHA-256 校验。仓库仅含应用（UI/语音/下载），引擎库需从另一仓库按 pinned commit 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 离线语音对话：端侧语音识别与朗读，免提模式麦克风自动续开
- Qwen4-35B-A3B 在 8 GB iPhone 运行，激活专家从闪存流式载入
- 5 个可选模型，SHA-256 校验、可断点的 Wi-Fi 后台下载或 USB 拷贝
- 提供 iPhone 16 Pro Max 等机型的逐项实测数据（tok/s、内存峰值、首 token 延迟）

## 适用场景

- 飞行模式下在 iPhone 上进行免提语音对话
- 本地读取照片并就图片提问
- 连接自己的 Gmail/Slack 账号后由本地模型检索邮件与频道

## 场景标签

`聊天机器人` `语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on iPhone. Choose from five AI models, up to Qwen4-35B, all running on the phone
> L77: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you
> L80: - **Flash-streamed 35B engine (`Sources/Engine/`):** `Qwen4Engine` adapts the prebuilt `libtfqwen4.a` Metal engine 

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 78 --> 488
    line [112, 197, 305, 356, 390, 414, 424, 432, 433, 438, 441, 446, 449, 454, 454]
```

2026-12-10 112 → 2026-12-27 454（+342）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `84bf4d0fb26c` · [字段定义](../../DATASET.md)*
