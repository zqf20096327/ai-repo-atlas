# ThinkOffApp/tensorfold-android

⭐ 176 · Java · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**离线安卓语音/文字聊天应用：模型在手机 GPU 上本地运行**

Android 端离线聊天应用 LocalFrontier，内置四个模型（LFM3-1.7B 至 Qwen4-35B-A3B），语音识别、语音回复与文本生成全部在手机上运行，无服务器与云端调用。引擎 TensorFold 通过 Vulkan 在 GPU 上运行模型，MoE 层按 token 按需从存储读取专家权重，并用 draft head 做两级推理。要求 12 GB 以上内存与 Vulkan 1.2。提供 OpenAI 兼容本地 API、语音控制手机、Canvas、本地工具调用。应用 AGPL-3.0，引擎 Apache 2.0。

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

- 四个模型全部在手机 GPU（Vulkan 1.2）上离线运行，最大 Qwen4-35B-A3B 约 47 GB
- MoE 专家按需从存储流式读取，配合 draft head 单次 GPU 产出两 token
- 对外提供 OpenAI 兼容 API（本机 Connect / 局域网 Server mode）
- 语音控制手机（control 版 APK）、本地工具调用与 Canvas 页面运行

## 适用场景

- 无网络环境下在手机上运行大模型对话
- 把手机作为局域网内的私有模型服务器供其他设备调用
- 语音指令操控手机应用与系统功能
- 聊天中生成并运行 HTML 页面

## 场景标签

`语音识别` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on Android. Choose from four AI models, up to Qwen4-35B, all running on the phone
> L129: No server and no cloud calls: the language models, speech recognition and spoken replies all run on the phone.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 0 --> 192
    line [13, 80, 115, 127, 143, 154, 157, 160, 162, 163, 164, 167, 170, 171, 173, 174, 173, 176, 176]
```

2026-12-10 13 → 2027-01-01 176（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2ba2445e55b9` · [字段定义](../../DATASET.md)*
