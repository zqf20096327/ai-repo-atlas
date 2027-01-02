# odorizzioficial/tecladoia

⭐ 15 · Kotlin · MIT · 推送 2026-12-12 · [GitHub](https://github.com/odorizzioficial/tecladoia) · [官网](https://www.youtube.com/@odorizzioficial) · 个人维护

**为 Android 键盘叠加 AI 文本处理条：纠正、翻译、语音输入**

一款 Kotlin + Jetpack Compose 编写的 Android 应用，以两种方式提供 AI 能力：一是悬浮在现有键盘（Gboard、Samsung Keyboard 等）上方的 AI 条，二是内置的完整键盘。功能包括纠正、改进、翻译、改写语气、摘要、重写和实时语音听写，结果直接应用到当前输入框。用户可自备 Gemini API Key（AES/GCM 加密存储于 Android Keystore），或使用离线模式：下载/导入 Gemma 模型，通过 LiteRT-LM 或 llama.cpp（Llamatik 库）在本地运行。附带计算器、世界时钟、提醒等工具和 4 种键盘布局。依赖 AccessibilityService 读取并替换任意应用中的文本；密码框和银行应用中 AI 条自动隐藏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮于现有键盘之上的 AI 条，支持纠正/翻译/摘要/改写语气等快捷操作
- 离线模式：导入或下载 Gemma 模型，经 LiteRT-LM 或 llama.cpp 本地推理
- 自定义提示词（Minhas Funções）可固定并拖拽排序
- API Key 经 Android Keystore AES/GCM 加密，无中间服务器、无遥测

## 适用场景

- 在不切换输入法的情况下翻译或润色任意应用中的文本
- 无网络环境下用本地模型做语音听写和文本处理
- 自带 API Key 的用户替代云键盘 AI 功能

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Um teclado Android com IA dentro.** Corrija, melhore, traduza, resuma e reescreva o que você digita, ou dite por v
> L13: - **Gemini (nuvem) ou IA offline:** use a sua chave do Gemini ou um modelo local (como o Gemma), que funciona sem i
> L22: 1. **Barra de IA sobre o seu teclado atual** (Gboard, Samsung Keyboard etc.): aparece em qualquer campo de texto, s

## 星数曲线

```mermaid
xychart-beta
    title "odorizzioficial/tecladoia 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 7 --> 16
    line [8, 11, 13, 14, 15, 15]
```

2026-10-26 8 → 2027-01-02 15（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `de3c2ac3ab38` · [字段定义](../../DATASET.md)*
