# ThinkOffApp/tensorfold-iphone

⭐ 424 · Swift · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护

**在 8 GB iPhone 上离线运行 Qwen 35B 的语音文字聊天应用**

iOS 应用：在 iPhone 本地运行 Qwen4-35B-A3B（NVFP4）模型，提供语音与文字聊天，无服务器、无云端调用。语音链路使用 Apple 设备端 SFSpeechRecognizer 识别、AVSpeechSynthesizer 朗读，边生成边播报，支持免提连续对话与打断。引擎经 Metal 将仅活跃的 MoE 专家从闪存流式读入 1536 MB 缓存，峰值内存约 4.3 GiB。需从源码构建签名，需付费 Apple 开发者账号的内存扩展 entitlement；目前仅在 iPhone 16 Pro Max 上实测过。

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

- 模型、语音识别与语音合成全部本地运行，飞行模式可对话
- 仅活跃专家流式读取的 Metal 引擎，峰值内存约 4.3 GiB，实测 4-6 tok/s
- 应用内 Hugging Face 模型下载，SHA-256 校验、断点续传，或 USB 拷贝
- 实测数据表：tok/s、首 token 延迟、加载时间、峰值内存

## 适用场景

- 无网络环境下在手机上进行语音对话
- 在设备端运行大参数 MoE 模型做文本问答
- 研究 iOS 上大模型闪存流式加载的工程实现

## 场景标签

`语音 Agent` `聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat for iPhone running Qwen4-35B-A3B (NVFP4) completely on device
> L37: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you
> L40: - **Flash-streamed 35B engine (`Sources/Engine/`):** `Qwen4Engine` adapts the prebuilt `libtfqwen4.a` Metal engine 

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 81 --> 455
    line [112, 197, 305, 356, 390, 414, 424]
```

2026-12-10 112 → 2026-12-17 424（+312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `03f76c5def9f` · [字段定义](../../DATASET.md)*
