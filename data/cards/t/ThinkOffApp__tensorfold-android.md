# ThinkOffApp/tensorfold-android

⭐ 157 · Java · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**在 Android 手机 GPU 上离线运行 Qwen4-35B 的语音/文字聊天应用**

Android 应用，在手机本地运行 Qwen4-35B-A3B（NVFP4）离线语音与文字聊天：模型约 47 GB，超过手机内存，引擎常驻部分权重、按 token 从存储流式读取 MoE 专家并设缓存；通过 Vulkan 计算着色器在 GPU 上运行（要求 Vulkan 1.2，无 CPU 路径），用 draft head 实现单次 GPU pass 出两个 token。语音识别与合成用 Android 自带端侧能力，无网络回退。应用 AGPL-3.0，引擎 Apache 2.0 独立仓库。仅在两款三星机型上测过，预览版。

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

- MoE 专家按需从手机存储流式读取，配合有界专家缓存
- Vulkan 计算着色器 GPU 推理，要求设备支持 Vulkan 1.2
- draft head 单次 pass 校验两个 token 的推测解码
- 语音识别与合成均走 Android 端侧，无网络回退

## 适用场景

- 在旗舰 Android 手机上无网络运行本地大模型对话
- 免提语音聊天与端侧语音识别/合成
- 在手机上让模型生成并预览小型 HTML 页面

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat for Android running Qwen4-35B-A3B (NVFP4) completely on device
> L33: No server and no cloud calls: the 35B language model, speech recognition and spoken replies all run on the phone.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 171
    line [13, 80, 115, 127, 143, 154, 157]
```

2026-12-10 13 → 2026-12-17 157（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `bd2cf7bfd1e8` · [字段定义](../../DATASET.md)*
