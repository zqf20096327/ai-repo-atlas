# microsoft/FoundryLocalAndroid

⭐ 108 · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/microsoft/FoundryLocalAndroid) · 组织维护

**Android 端侧生成式 AI 推理 SDK，无需云端运行模型**

微软提供的 Android 端侧 AI 推理解决方案，以 Kotlin API 供应用在本地下载、加载并运行生成式模型，支持流式聊天补全、文件与实时音频转录、多轮对话及模型缓存管理。提供两种部署模式：IPC 模式通过独立的 Foundry Local 服务应用进程执行推理以保持 APK 体积小；Embedded 模式将含原生库的完整推理引擎打包进应用，自包含运行。各模式以独立 AAR 从 GitHub Releases 分发，SDK 部分不适用仓库的 MIT 许可。项目处于 Preview 阶段，API 与行为可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- IPC 与 Embedded 两种部署模式，共用同一 Kotlin API
- 支持流式聊天补全与文件/实时音频转录
- 模型下载、加载、卸载与缓存管理，含进度回调与协程取消
- 可选生成参数控制（temperature、top-k、top-p、max tokens）

## 适用场景

- 在 Android 应用中离线运行聊天与语音转录模型
- 对隐私有要求、不想将数据发往云端的端侧 AI 功能
- APK 体积受限时通过 IPC 模式借助服务应用推理

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L4:  Run generative AI models directly on Android devices — no cloud, no cost per request, fully private.
> L30: Foundry Local runs AI models on the Android device. Choose one deployment mode:
> L31: - **IPC mode** — Your app includes a thin SDK library (no native code). Inference runs in the Foundry Local service

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FoundryLocalAndroid 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 48 --> 110
    line [53, 66, 70, 73, 74, 76, 79, 80, 81, 82, 83, 86, 87, 90, 93, 94, 97, 99, 101, 102, 103, 105, 105]
```

2026-11-07 53 → 2026-12-08 105（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3b356b0809a1` · [字段定义](../../DATASET.md)*
