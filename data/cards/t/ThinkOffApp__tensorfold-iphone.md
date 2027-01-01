# ThinkOffApp/tensorfold-iphone

⭐ 470 · Swift · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护

**在 iPhone 上离线运行大模型语音/文本聊天的 iOS 应用**

iOS 应用，在手机本地运行五个模型（最大 Qwen4-35B-A3B）实现离线语音与文本聊天，无服务器与云调用。语音链路基于 Apple 端上 SFSpeechRecognizer 与 AVSpeechSynthesizer；引擎通过 Metal 从闪存按需流式加载活跃路由专家。支持照片理解、Canvas 页面生成、日历/提醒/笔记工具及 Gmail/Drive/Slack 桥接。需 8 GB 内存 iPhone、付费开发者账号的内存提升 entitlement；Qwen4 约 47 GB 存储。应用 AGPL-3.0，引擎 Apache 2.0。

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

- 35B MoE 模型在 8 GB iPhone 上离线运行，权重按需从闪存流式加载
- 端上语音闭环：识别、逐句合成朗读、免提连续对话与打断
- 模型经 SHA-256 校验的清单下载，支持断点续传与 USB 拷贝
- 附带实测 tok/s、prefill、内存峰值等数据表

## 适用场景

- 飞行模式下用语音与手机上的大模型对话
- 在无网络环境进行本地文本问答与代码生成
- 让本地模型读取 Gmail/Drive/Slack 中的个人内容

## 场景标签

`AI 助手` `语音 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  Offline voice and text chat on iPhone. Choose from five AI models, up to Qwen4-35B, all running on the phone
> L88: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 77 --> 505
    line [112, 197, 305, 356, 390, 414, 424, 432, 433, 438, 441, 446, 449, 454, 470, 470]
```

2026-12-10 112 → 2027-01-01 470（+358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c5d112ade500` · [字段定义](../../DATASET.md)*
