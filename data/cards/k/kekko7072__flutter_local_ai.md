# kekko7072/flutter_local_ai

⭐ 52 · Dart · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kekko7072/flutter_local_ai) · [官网](https://pub.dev/packages/flutter_local_ai) · 个人维护

**Flutter 插件：统一调用各 OS 内置 AI 模型做本地推理**

一个 Flutter package，通过原生系统 API 在端侧进行 AI 推理：iOS/macOS 走 Apple FoundationModels，Android 走 ML Kit GenAI（Gemini Nano），Windows 走 Windows AI APIs，Web 走 Chrome Prompt API。应用不打包模型权重，模型由操作系统/浏览器管理。提供的能力包括文本生成（阻塞或流式）、JSON Schema 约束的结构化输出、工具调用，以及生成由 genui 运行时渲染的类型化 UI 模块。限制：各平台能力差异大（Android 无工具调用，Windows 端未在设备上验证），运行依赖设备满足各厂商硬件与系统版本要求。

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

- 统一 API 调用四端系统自带模型，应用不捆绑模型权重
- 支持 JSON Schema 约束的结构化输出与原生工具调用
- 端侧生成 genui UI 模块规格并可在生成后经工具调用操作
- 提供 capabilities/availability 探测接口，按设备实际能力回退

## 适用场景

- 在 Flutter 应用中接入 iOS/Android/Windows 系统自带 AI 模型做离线文本生成
- 在端侧生成结构化 JSON 数据
- 为应用生成并渲染小型的 AI 驱动 UI 模块
- 按设备能力探测结果决定是否回退到服务器或自带模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A Flutter package that provides a unified API for local AI inference on Android with *ML Kit GenAI*, on Apple Platfo
> L7: Text generation (blocking or streamed), structured JSON outputs, tool calling, and **generative UI**: the on-device 
> L104: flutter pub add flutter_local_ai

## 星数曲线

```mermaid
xychart-beta
    title "kekko7072/flutter_local_ai 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-12", "2026-11-16", "2026-11-25", "2026-12-06"]
    y-axis "stars" 48 --> 53
    line [49, 50, 51, 52, 52]
```

2026-11-06 49 → 2026-12-06 52（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0b265fcc37a4` · [字段定义](../../DATASET.md)*
