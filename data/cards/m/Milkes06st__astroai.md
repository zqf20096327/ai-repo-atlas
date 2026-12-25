# Milkes06st/astroai

⭐ 3 · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Milkes06st/astroai) · [官网](https://astro.zetro.sbs) · 个人维护

**Android 离线本地 LLM 客户端，基于 GGUF 无需联网**

一款 Android 本地大模型聊天应用，通过 llama.cpp（arm64-v8a）在手机端直接运行 GGUF 模型，全程离线。支持从 Hugging Face 按仓库或直链下载 .gguf 模型，也可从手机存储导入；自动读取 GGUF 内置 chat_template（Qwen、Llama 3、Gemma、Mistral 等）。提供思考模式折叠卡片、表格/代码/SVG 渲染、分享链接、后台下载与模型空中更新，聊天记录经 Android Keystore 以 AES-256-GCM 加密。安装方式为 APK（Android 8.0+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 llama.cpp 在手机本地运行 GGUF 模型，完全离线
- 支持从 Hugging Face 下载任意 .gguf 模型或从本地导入
- 自动识别 GGUF 内置 chat_template（Qwen、Llama 3、Gemma、Mistral 等）
- 生成温度/Top-K/Top-P/重复惩罚等生成参数可调

## 适用场景

- 无网络环境下在手机上与本地大模型对话
- 下载并试用 Hugging Face 上的 GGUF 格式模型
- 注重隐私、聊天记录只留在本地的移动端推理

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L5:  Лёгкий локальный ИИ для Android. Работает полностью офлайн на вашем устройстве.
> L12: - **Полностью локально и офлайн:** модели запускаются прямо на смартфоне через `llama.cpp` (`arm64-v8a`), без интер

## 星数曲线

```mermaid
xychart-beta
    title "Milkes06st/astroai 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ed53a4433e87` · [字段定义](../../DATASET.md)*
