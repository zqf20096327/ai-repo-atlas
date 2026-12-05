# rferrari/boar-app

⭐ 46 · C · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rferrari/boar-app) · [官网](https://boarapp.com) · 个人维护

**安卓离线研究助手：断网也能问答并给出本地出处**

开源 Android 原生应用（Kotlin + Jetpack Compose），内置 llama.cpp 通过 JNI 做本地推理，首次启动下载答案模型（Qwen3 4B 或 1.7B，按手机内存选择）、BGE Small 检索模型与 Wikipedia Vital Articles 知识包，此后在飞行模式下回答问题，引用内置维基条目、知识包与用户文档并可点开原文。无账号、无服务器、无 Google Play Services 依赖；提供 Boar Labs 实验插件系统（含 stable-diffusion.cpp 绘图）。需 Android 8+ 的 64 位 ARM 手机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 llama.cpp 推理，断网状态下问答、搜索与来源查看
- 回答附带本地引用，可点击查看原文段落
- 按手机内存自动选择 Qwen3 4B（约 2.5GB）或 1.7B（约 1.1GB）
- Boar Labs 插件系统与离线完整 APK 打包分支

## 适用场景

- 飞行模式或无网络环境下查阅资料并获得带出处的回答
- 在无 Google Play Services 的手机（如 GrapheneOS）上使用本地 AI 助手
- 在手机上检索自己的文档与内置维基知识包

## 场景标签

`AI 助手` `图像生成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L12:  An open-source research assistant that runs on your phone and shows where every answer came from.
> L22: BOAR downloads a small language model and the knowledge you pick once, then answers
> L27: It is a native Android app written in Kotlin with Jetpack Compose. Inference is

## 星数曲线

```mermaid
xychart-beta
    title "rferrari/boar-app 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-29", "2026-12-05"]
    y-axis "stars" 41 --> 47
    line [44, 42, 44, 45, 46, 46]
```

2026-11-02 44 → 2026-12-05 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `df42d42ab675` · [字段定义](../../DATASET.md)*
