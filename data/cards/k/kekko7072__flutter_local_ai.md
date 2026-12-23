# kekko7072/flutter_local_ai

⭐ 53 · Dart · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kekko7072/flutter_local_ai) · [官网](https://pub.dev/packages/flutter_local_ai) · 个人维护

**调用 iOS/Android/Windows 系统自带模型做本地 AI 推理的 Flutter 插件**

面向 Flutter 开发者的插件，通过各平台原生 API 访问操作系统管理的模型：Android 用 ML Kit GenAI（Gemini Nano），Apple 用 FoundationModels（可选 Private Cloud Compute），Windows 用 AI Foundry，Web 用 Chrome Prompt API。应用本身不捆绑模型权重，由系统准备模型资产。API 覆盖文本生成（阻塞/流式）、JSON Schema 约束输出、工具调用与 genUI 模块。默认执行策略为 onDeviceOnly，云回退需显式开启；Windows 端文本生成与流式标注为未在设备上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零捆绑模型：通过 OS 原生 API 使用系统管理的模型权重
- 支持文本生成、流式、JSON Schema 结构化输出与工具调用
- genUI：端侧模型生成可渲染的 typed-block UI 模块
- 默认 onDeviceOnly，云执行（PCC/Firebase）需显式 opt-in

## 适用场景

- Flutter 应用中接入 iOS/Android/Windows 系统自带模型做端侧推理
- 生成符合 JSON Schema 的结构化输出并解析
- 在保持默认端侧执行的同时按需开启云回退策略

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A Flutter API for zero-bundled-model AI: Android Gemini Nano/Firebase AI Logic,
> L17: **This package uses OS-managed models through native APIs, with no app-bundled model checkpoint.**
> L155: flutter pub add flutter_local_ai

## 星数曲线

```mermaid
xychart-beta
    title "kekko7072/flutter_local_ai 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-13", "2026-12-23"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-24 51 → 2026-12-23 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `be79cd30691c` · [字段定义](../../DATASET.md)*
