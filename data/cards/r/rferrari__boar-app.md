# rferrari/boar-app

⭐ 46 · C · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rferrari/boar-app) · [官网](https://boarapp.com) · 个人维护

**离线可用的 Android 本地 AI 研究助手，答案带本地出处引用**

一款原生 Android 应用：首次设置下载小型语言模型与用户选择的知识包后，可在无网络状态下回答问题。答案引用本地来源（内置维基百科条目、知识包、用户文档），点击引文可查看原文段落。推理通过 JNI 调用 llama.cpp，检索模型为 BGE Small，答案模型为 Qwen3 1.7B/4B（按手机内存自动选择）。无账号、无服务器、无 Google Play Services 依赖；实验性插件系统（Boar Labs）通过编译开关启用。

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

- 飞行模式下回答问题，答案引用本地来源并可点击查看原文
- llama.cpp 经 JNI 本地推理，Qwen3 模型按手机内存自动选择
- 可选完全离线 APK（模型与知识包内置，无需网络）
- Boar Labs 插件系统，含 stable-diffusion.cpp 绘图插件

## 适用场景

- 无网络环境下查阅带出处的资料问答
- 在手机上基于个人文档做离线研究
- 搜索并加载 Hugging Face 上的 GGUF 模型

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L12:  An open-source research assistant that runs on your phone and shows where every answer came from.
> L27: It is a native Android app written in Kotlin with Jetpack Compose. Inference is
> L28: llama.cpp, called through JNI. What we

## 星数曲线

```mermaid
xychart-beta
    title "rferrari/boar-app 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-16", "2026-11-29", "2026-12-06"]
    y-axis "stars" 41 --> 47
    line [42, 44, 45, 46, 46]
```

2026-11-06 42 → 2026-12-06 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3ec80b018d7e` · [字段定义](../../DATASET.md)*
