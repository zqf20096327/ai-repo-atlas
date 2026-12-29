# ThinkOffApp/tensorfold-android

⭐ 173 · Java · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**安卓离线语音文字聊天应用：模型完全在手机 GPU/NPU 上运行**

Android 应用 LocalFrontier，通过 TensorFold 引擎在手机本机运行四个模型（LFM3-1.7B 至 Qwen4-35B-A3B），语音识别与语音回复均在设备上完成，无云调用。要求 12 GB 以上内存、Vulkan 1.2 与模型所需存储空间（约 4–49 GB）。MoE 层的专家按需从存储读取，Fast 模式在特定 Snapdragon NPU 上读取提示词。提供 OpenAI 兼容 API 供本机其他应用或同 Wi-Fi 设备调用，另含 Canvas、工具调用、手机语音控制等版本差异功能。应用为 AGPL-3.0，引擎为 Apache 2.0。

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

- 四个模型可选，最大 Qwen4-35B-A3B（约 47 GB）在手机上运行
- MoE 专家按需从存储读取加有界缓存，突破手机内存限制
- Fast 模式在 Snapdragon Hexagon NPU (v81) 上读取提示词
- OpenAI 兼容 API：本机应用与同 Wi-Fi 设备可共享该模型

## 适用场景

- 无网络或不愿使用云端时在手机上离线对话
- 把手机当作局域网内的私有模型服务器
- 语音方式控制手机操作其他应用
- 在聊天中生成并运行 HTML 页面（Canvas）

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on Android. Choose from four AI models, up to Qwen4-35B, all running on the phone
> L117: No server and no cloud calls: the language models, speech recognition and spoken replies all run on the phone.
> L104: LocalFrontier shares its on-device model through an OpenAI-compatible API, so other software can use a

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 190
    line [13, 80, 115, 127, 143, 154, 157, 160, 162, 163, 164, 167, 170, 171, 173, 174, 173, 173]
```

2026-12-10 13 → 2026-12-29 173（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5fd369c9dad2` · [字段定义](../../DATASET.md)*
