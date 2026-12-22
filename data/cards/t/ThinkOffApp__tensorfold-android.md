# ThinkOffApp/tensorfold-android

⭐ 167 · Java · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**Android 离线语音与文字聊天应用：在手机 GPU 上本地运行大模型**

面向 Android 用户的离线 AI 聊天应用 LocalFrontier，内置四款可选模型（最大 Qwen4-35B-A3B，约 47 GB），通过 TensorFold 引擎在手机 GPU（Vulkan）上推理，无服务器与云端调用。 mixture-of-experts 专家按需从存储读取、draft head 双 token 投机解码、Fast mode 在 Snapdragon NPU 上读取 prompt。语音识别与合成使用 Android 自带端上能力。提供 OpenAI 兼容 API（Connect/Server mode）供其他应用或同 Wi-Fi 设备调用。要求 12 GB RAM、Vulkan 1.2；部分机型 GPU 校验不通过。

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

- 四款模型端上运行，最大 Qwen4-35B-A3B（约 47 GB），MoE 专家按需从存储流式读取
- 通过 Vulkan compute shaders 在手机 GPU 推理，无云端调用
- OpenAI 兼容 API：本机 Connect 与同 Wi-Fi Server mode 两种共享方式
- 端上语音识别与合成、Canvas 实时运行模型生成的 HTML 页面、端上工具（闹钟/日历/便签等）

## 适用场景

- 无网络环境下在手机上离线对话与语音交流
- 把手机当作私有模型服务器，供同 Wi-Fi 内笔记本/平板调用
- 在聊天中生成并即时预览 HTML 页面（Canvas）
- 通过端上 agent 工具设置闹钟、日历事件与便签

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on Android. Choose from four AI models, up to Qwen4-35B, all running on the phone
> L89: No server and no cloud calls: the language models, speech recognition and spoken replies all run on the phone.
> L93:  phone's storage, with a bounded cache of recently used experts. The engine runs on the GPU through Vulkan compute

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 182
    line [13, 80, 115, 127, 143, 154, 157, 160, 162, 163, 164, 167]
```

2026-12-10 13 → 2026-12-22 167（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a4f4c4615e48` · [字段定义](../../DATASET.md)*
