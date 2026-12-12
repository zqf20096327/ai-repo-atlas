# ThinkOffApp/tensorfold-iphone

⭐ 305 · Swift · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护

**在 8GB iPhone 上离线运行 Qwen4-35B 语音/文字聊天的 iOS 应用**

iOS 应用，将 Qwen4-35B-A3B（NVFP4）完全在设备端运行：语音经 Apple SFSpeechRecognizer（禁网）识别，句子分块后由 AVSpeechSynthesizer 朗读，实现免提对话；模型权重仅将激活的 MoE 专家从闪存流式读入 1536 MB 缓存，实测峰值内存约 4.3 GiB、4-6 tok/s。应用仓库为 AGPL-3.0，底层 TensorFold 引擎独立仓库为 Apache 2.0。预览版仅在 iPhone 16 Pro Max 上验证，需 47 GB 存储与付费开发者账号的内存扩展 entitlement。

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

- 语音识别、生成与朗读全部离线完成，无服务器与云调用
- MoE 专家按需从闪存流式加载，峰值内存约 4.3 GiB
- 应用内模型下载带 SHA-256 校验与断点续传，或经 USB 拷贝
- 提供实时遥测（prefill/decode tok/s、峰值内存）与 34 个 macOS 单元测试

## 适用场景

- 飞行模式下在 iPhone 上进行离线语音对话
- 在无网络的设备上本地运行大参数量 MoE 模型
- 研究闪存流式推理与内存受限部署方案

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat for iPhone running Qwen4-35B-A3B (NVFP4) completely on device
> L37: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you
> L39: - **On-device voice chat (`Sources/Voice/`):** `SpeechCapture` streams microphone input through Apple's on-device `

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 104 --> 205
    line [112, 197]
```

2026-12-10 112 → 2026-12-12 197（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f03f07e38959` · [字段定义](../../DATASET.md)*
