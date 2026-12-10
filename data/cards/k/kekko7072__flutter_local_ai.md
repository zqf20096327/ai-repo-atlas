# kekko7072/flutter_local_ai

⭐ 52 · Dart · MIT · 推送 2026-12-09 · [GitHub](https://github.com/kekko7072/flutter_local_ai) · [官网](https://pub.dev/packages/flutter_local_ai) · 个人维护

**Flutter 开发者调用 iOS/Android/Windows 系统自带 AI 模型的统一插件**

提供统一 Dart API，使 Flutter 应用在 Apple 平台调用 FoundationModels、在 Android 调用 ML Kit GenAI（Gemini Nano）、在 Windows 调用 Windows AI APIs、在 Web 调用 Chrome Prompt API，模型由操作系统或浏览器管理，应用不打包模型权重。支持文本生成（阻塞/流式）、JSON Schema 约束的结构化输出、工具调用与 genUI 模块生成；提供 one-shot 与 session 两套 API。平台能力为运行时属性，需通过 capabilities/availability 探测；Windows 运行要求 Copilot+ PC 或受支持 GPU 且应用须打包为 MSIX。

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

- 统一 API 接入四端系统自带模型，无需应用捆绑模型权重
- 支持流式生成、JSON Schema 结构化输出与原生工具调用（按平台而异）
- genUI：设备端将自然语言目标转为可渲染的 genui 模块规格
- 提供 LocalAi.capabilities()/availability() 运行时能力探测与回退路径

## 适用场景

- 在 Flutter 应用中调用手机系统自带模型做文本生成
- 按 JSON Schema 生成结构化输出并解析
- 让设备端模型生成并操作 genUI 界面模块

## 场景标签

 · 领域:移动/跨平台开发工具

## 证据(README 行号)

> L5: A Flutter package that provides a unified API for local AI inference on Android with *ML Kit GenAI*, on Apple Platfo
> L7: Text generation (blocking or streamed), structured JSON outputs, tool calling, and **generative UI**: the on-device 
> L63: Two surfaces, one implementation: the prompt-oriented API is a facade over

## 星数曲线

```mermaid
xychart-beta
    title "kekko7072/flutter_local_ai 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-16", "2026-11-25", "2026-12-10"]
    y-axis "stars" 48 --> 53
    line [49, 50, 51, 52, 52]
```

2026-11-11 49 → 2026-12-10 52（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a08213c1e2e5` · [字段定义](../../DATASET.md)*
