# ThinkOffApp/tensorfold-android

⭐ 160 · Java · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**安卓离线语音文字聊天应用：在手机 GPU 上本地运行 35B 模型**

Android 应用（APK 名为 LocalFrontier），在手机上完全离线运行 Qwen4-35B-A3B (NVFP4)：模型经 Vulkan 计算着色器跑在 GPU，Mixture-of-Experts 层按需从存储读取专家权重并带缓存；语音识别与合成使用系统自带组件。提供 Exact/Fast 两种模式（Fast 在 Snapdragon NPU 上读取 prompt）、OpenAI 兼容的本地 API（TensorFold Connect）、Canvas 模式实时运行模型生成的 HTML、设备端工具（闹钟/日历/笔记）。要求 12 GB 以上 RAM、约 49 GB 存储与 Vulkan 1.2；仅在两款 Samsung 机型上测过。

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

- Qwen4-35B-A3B 经 Vulkan 完全在手机 GPU 上运行，无云端调用
- MoE 专家权重按需从存储流式读取，配合专家缓存
- OpenAI 兼容本地 API，可共享给同机其他应用或同网段设备
- Fast mode 用 Snapdragon Hexagon NPU 读取 prompt

## 适用场景

- 在没有网络的环境下用手机离线对话
- 把手机作为局域网内的私有模型服务器
- 让模型在手机上生成并在 Canvas 中运行 HTML 页面
- 离线语音对话与设备端工具操作

## 场景标签

`聊天机器人` `AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat for Android running Qwen4-35B-A3B (NVFP4) completely on device
> L66: No server and no cloud calls: the 35B language model, speech recognition and spoken replies all run on the phone.
> L53: LocalFrontier shares its on-device model through an OpenAI-compatible API, so other software can use a

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 174
    line [13, 80, 115, 127, 143, 154, 157, 160]
```

2026-12-10 13 → 2026-12-18 160（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9d65244e5bab` · [字段定义](../../DATASET.md)*
