# ThinkOffApp/tensorfold-android

⭐ 176 · Java · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**安卓离线语音/文本聊天：Qwen4-35B 在手机 GPU 上本地运行**

面向 Android 用户的应用 LocalFrontier，提供完全离线的语音与文本聊天，内置四款模型（LFM3-1.7B 至 Qwen4-35B-A3B），通过 Vulkan 在手机 GPU 上推理，Fast 模式可在 Snapdragon NPU 上读取提示词。附 Dreamworld 绘本生成（故事/图像/声音/朗读模型均在手机上运行）、Remote 语音控制手机、OpenAI 兼容 API（Connect/Server 模式）供其他应用与设备调用。要求 12 GB 以上内存与 Vulkan 1.2；APK 约 47 GB（Qwen4）。应用 AGPL-3.0，引擎 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 四款模型可切换，Qwen4-35B-A3B 全程在手机 GPU 上运行
- Dreamworld 在手机端生成六页绘本（故事+图像+声音+朗读）
- OpenAI 兼容 API：Connect（127.0.0.1:8765/v1）与 Server 模式
- Remote 控制版可通过语音操作手机其他应用

## 适用场景

- 无网络环境下在手机上与本地大模型聊天
- 把手机作为局域网内其他设备的私有模型服务器
- 在手机上生成图文声音绘本
- 语音指令控制手机应用操作

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on Android. Choose from four AI models, up to Qwen4-35B, all running on the phone
> L190: The language models, speech recognition and spoken replies all run on the phone, without a server. Web search, con

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 192
    line [13, 80, 115, 127, 143, 154, 157, 160, 162, 163, 164, 167, 170, 171, 173, 174, 173, 176, 176]
```

2026-12-10 13 → 2027-01-02 176（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ff0b6cef84e6` · [字段定义](../../DATASET.md)*
