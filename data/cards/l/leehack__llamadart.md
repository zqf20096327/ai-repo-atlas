# leehack/llamadart

⭐ 93 · Dart · MIT · 推送 2026-11-28 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**给 Dart/Flutter 开发者的端上 LLM 推理包**

llamadart 是一个 Dart 包，为 Flutter/Dart 应用提供端上 LLM 推理：GGUF 模型经 llama.cpp 运行，.litertlm 包经 LiteRT-LM 运行，统一在单一 Dart API 后，覆盖 Android、iOS、macOS、Linux、Windows 与 Web（Web 为实验性）。能力包括流式聊天与文本生成、结构化 JSON 输出、工具调用、嵌入、重排序、多模态输入、语音识别与合成、以及原生平台文生图（预览）。模型加载到设备后原生推理无需网络；消费者无需本地 C++ 工具链，构建钩子自动解析原生运行时归档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF（llama.cpp）与 .litertlm（LiteRT-LM）双运行时按模型文件类型自动路由
- 流式生成、结构化 JSON 输出、工具调用与可取消任务句柄
- 嵌入、重排序、多模态输入、语音转文本与文本转语音、原生文生图（预览）
- 运行时 LoRA 适配器、可观测性钩子与类型化能力检查

## 适用场景

- 在 Flutter 应用中离线运行 GGUF 本地大模型
- 移动端集成带工具调用的多轮对话与语音输入输出
- 在浏览器中经 WebGPU 桥运行本地模型
- 在设备端做嵌入、重排序与图像生成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `llamadart` is a Dart package for on-device inference. It runs GGUF models
> L8: through `llama.cpp` and `.litertlm` bundles through LiteRT-LM, on Android, iOS,
> L9: macOS, Linux, Windows and the web, behind one Dart API. Web support is
> L49: All five engine types implement `LlamadartEngine<C extends EngineCapabilities>`

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-27", "2026-11-29"]
    y-axis "stars" 77 --> 94
    line [78, 79, 81, 78, 88, 91, 92, 93, 93]
```

2026-10-27 78 → 2026-11-29 93（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `1142f41c91fc` · [字段定义](../../DATASET.md)*
