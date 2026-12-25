# leehack/llamadart

⭐ 98 · Dart · MIT · 推送 2026-12-24 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**为 Flutter/Dart 开发者提供跨平台端侧 LLM 推理的统一 API 库**

llamadart 是一个 Dart/Flutter 包，将 GGUF 模型路由到 llama.cpp、`.litertlm` 包路由到 LiteRT-LM，在 Android、iOS、macOS、Linux、Windows 与 Web 上以同一套 API 运行端侧推理。提示内容留在设备上，无推理服务器与 API key，原生平台下载模型后无需网络。功能覆盖流式生成、多轮会话、结构化输出、工具调用、多模态输入、嵌入/重排、语音转写与文生图；Web 支持为实验性，不支持的组合抛出异常而非静默降级。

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

- 同一 API 路由 GGUF→llama.cpp 与 .litertlm→LiteRT-LM，覆盖六类平台
- 无推理服务器与 API key，原生目标模型下载后离线运行
- 支持工具调用、JSON Schema 结构化输出、LoRA 适配器与控制向量
- 多模态：视觉/音频/视频输入、语音转写与文生图（预览）

## 适用场景

- 在 Flutter 移动或桌面应用中离线运行本地 LLM 对话
- 在浏览器中以 WebGPU 加载 GGUF 模型做推理
- 为本地模型构建 RAG 检索（嵌入与重排）
- 端侧语音转写与文生图功能集成

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-25"]
    y-axis "stars" 91 --> 99
    line [92, 93, 94, 95, 97, 98, 98]
```

2026-11-26 92 → 2026-12-25 98（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9bf69fa9a74e` · [字段定义](../../DATASET.md)*
