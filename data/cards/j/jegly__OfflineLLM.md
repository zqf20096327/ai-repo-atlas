# jegly/OfflineLLM

⭐ 317 · Kotlin · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/jegly/OfflineLLM) · [官网](https://jegly.xyz) · 个人维护

**Android 离线本地 LLM 聊天应用，经 llama.cpp 在设备端运行 GGUF 模型**

面向 Android 用户的全离线聊天应用：无网络权限，通过 llama.cpp 在设备端推理 GGUF 模型，运行时按 SoC 特性选择 CPU 内核变体，可选 Vulkan GPU 卸载并自动回退 CPU。功能包括流式输出、增量 prompt 处理、导入任意 GGUF 模型、多会话管理、75+ 语言翻译、TTS、加密设置、生物识别锁与 APK 签名证书防篡改校验。发布为单个 APK，需 Android 13+ 与 arm64-v8a，模型需用户自行从 HuggingFace 下载导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- GGUF 模型经 llama.cpp 设备端推理，运行时按 CPU 特性分派内核
- 可选 Vulkan GPU 卸载，失败自动回退 CPU
- 零网络权限、加密设置、生物识别锁与 ML-DSA-87 后量子签名
- 长对话增量处理，仅处理新增消息

## 适用场景

- 在 Android 手机上无网络运行本地 GGUF 模型对话
- 隐私敏感场景下的离线 AI 聊天
- 在低端 RAM 设备上运行小模型（如 270M）

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: The only Android LLM app that has 0 Network connectivity. All LLM inference runs on-device via llama.cpp.
> L34: - **100% Offline** — no INTERNET permission in the manifest, cannot phone home
> L35: - **On-Device Inference** — GGUF models via llama.cpp; runtime CPU dispatch picks the best kernel set (dotprod / fp

## 星数曲线

```mermaid
xychart-beta
    title "jegly/OfflineLLM 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 297 --> 318
    line [298, 301, 300, 301, 303, 305, 306, 305, 307, 308, 310, 312, 313, 315, 317, 317]
```

2026-12-03 298 → 2027-01-01 317（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `62ed1cc45c50` · [字段定义](../../DATASET.md)*
