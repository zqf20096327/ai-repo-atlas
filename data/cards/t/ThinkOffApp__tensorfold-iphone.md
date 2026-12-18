# ThinkOffApp/tensorfold-iphone

⭐ 432 · Swift · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护

**在 8 GB iPhone 上离线运行 35B 模型的语音/文字聊天应用**

iOS 应用，在 iPhone 本地离线运行 Qwen4-35B-A3B (NVFP4) 与 Inkling 2 Mini 模型，提供语音与文字聊天：麦克风输入经 Apple 端上 SFSpeechRecognizer 识别，回复经 AVSpeechSynthesizer 朗读，无服务器与云调用。引擎以预编译 Metal 静态库接入，仅把活跃路由专家从闪存流式读入有限缓存以控制峰值内存。模型可经应用内 Wi-Fi 下载（SHA-256 校验、断点续传）或 USB 拷贝。仓库为预览版，实测仅在 iPhone 16 Pro Max 上进行。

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

- 35B 模型完全离线端上运行，飞行模式下可语音对话
- 活跃专家从闪存流式读取，峰值内存约 4.3 GiB
- 端上语音识别与合成，边生成边朗读的免提对话
- 应用内模型下载带 SHA-256 校验与 USB 拷贝两种途径

## 适用场景

- 在无网络的 iPhone 上进行语音或文字对话
- 在一部手机上本地运行混合专家大模型
- 研究端上 LLM 的闪存流式加载与内存控制做法

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat for iPhone running Qwen4-35B-A3B (NVFP4) completely on device
> L37: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you
> L39: - **On-device voice chat (`Sources/Voice/`):** `SpeechCapture` streams microphone input through Apple's on-device `

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 80 --> 464
    line [112, 197, 305, 356, 390, 414, 424, 432]
```

2026-12-10 112 → 2026-12-18 432（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0972666390ae` · [字段定义](../../DATASET.md)*
