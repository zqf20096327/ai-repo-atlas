# gergelyvagujhelyi/CalculatorM3

⭐ 49 · Kotlin · GPL-3.0 · 推送 2026-11-21 · [GitHub](https://github.com/gergelyvagujhelyi/CalculatorM3) · 个人维护

**隐私优先的 Android 计算器，可选端侧 AI 数学解题**

基于 Kotlin + Jetpack Compose 的 Android 计算器，覆盖表达式求值、实时结果预览、科学函数、历史记录与 Material 3 动态主题。可选的 AI Math Solver 通过拍照、手写或输入题目，调用本地模型（Gemma 系列，运行于 LiteRT-LM）生成分步解答，全部推理在设备端完成；答案翻译使用 Mozilla Firefox Translations 模型经 slimt 引擎在手机上执行。AI 功能需 6 GB+ RAM 设备并一次性下载 2.6–4.9 GB 模型，Gemma 3n 模型需 Hugging Face 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照/手写/输入三种方式触发的端侧分步数学解答
- Gemma 模型运行于 Google LiteRT-LM，GPU 加速并自动回退 CPU
- 答案语言翻译由 Mozilla Firefox Translations 模型在设备端完成
- AI 按钮可关闭，AC 连按七次可恢复

## 适用场景

- 在不联网上传数据的前提下解手写数学题
- 日常计算并保留可编辑表达式的历史记录
- 以本地语言阅读 AI 分步解答

## 场景标签

 · 领域:工具/移动应用

## 证据(README 行号)

> L5:  A clean, private calculator with an optional on-device AI math solver — no tracking, no ads.
> L32: - **AI Math Solver** — photograph handwritten math, write it on screen, or type a problem, and solve it on-device w
> L41: Point your camera at a handwritten math expression, write it on screen with your finger or a stylus, or type a prob

## 星数曲线

```mermaid
xychart-beta
    title "gergelyvagujhelyi/CalculatorM3 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 33 --> 50
    line [34, 36, 34, 37, 38, 40, 39, 42, 44, 45, 47, 48, 49, 49]
```

2026-10-29 34 → 2026-12-01 49（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `4607f86fffff` · [字段定义](../../DATASET.md)*
