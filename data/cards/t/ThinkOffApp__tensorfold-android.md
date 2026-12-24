# ThinkOffApp/tensorfold-android

⭐ 171 · Java · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**Android 离线语音与文字聊天应用，模型在手机 GPU 上运行**

名为 LocalFrontier 的 Android 应用，由 TensorFold 引擎驱动，内置四款模型（最大 Qwen4-35B-A3B，约 47 GB），通过 Vulkan 在手机 GPU 上运行，MoE 层专家权重按需从存储读取并带缓存。提供语音识别与语音回复（均在端上）、Canvas 模式运行模型生成的 HTML、OpenAI 兼容本地 API 供其他应用或同网设备调用。要求 12 GB 以上内存与 Vulkan 1.2；可通过 Releases 下载 APK、Google Play 测试版或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四款模型可选，最大 Qwen4-35B-A3B 约 47 GB，运行在手机 GPU（Vulkan）
- Fast 模式在 Snapdragon 的 Hexagon NPU 上读取提示词
- TensorFold Connect 提供 OpenAI 兼容本地 API 与服务器模式
- 端上语音识别与语音合成，无网络回退

## 适用场景

- 无网络环境下在手机上进行语音或文字对话
- 把手机作为局域网内的私有模型服务器供笔记本调用
- 让本地模型执行定时器、日历、笔记等设备端操作

## 场景标签

`聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on Android. Choose from four AI models, up to Qwen4-35B, all running on the phone
> L98: No server and no cloud calls: the language models, speech recognition and spoken replies all run on the phone.
> L111: - **On-device voice (`SpeechLoop`, `SpeechText`):** Android's own on-device speech recogniser and text-to-speech, 

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 186
    line [13, 80, 115, 127, 143, 154, 157, 160, 162, 163, 164, 167, 170, 171]
```

2026-12-10 13 → 2026-12-24 171（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4d49046000fb` · [字段定义](../../DATASET.md)*
