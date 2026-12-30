# leehack/llamadart

⭐ 100 · Dart · MIT · 推送 2026-12-29 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Flutter/Dart 开发者在设备端本地运行 GGUF 与 LiteRT-LM 模型**

面向 Flutter 与 Dart 应用的设备端 LLM 推理库：通过统一 API 将 GGUF 模型路由到 llama.cpp，将 .litertlm 包路由到 LiteRT-LM，覆盖 Android、iOS、macOS、Linux、Windows 与 Web。提示词留在设备上，无推理服务器与 API key，原生平台模型下载后可离线运行。功能含流式生成、结构化输出、工具调用、多模态输入、语音转写、图像生成（预览）、嵌入与 LoRA。Web 支持为实验性，各平台能力随运行时与设备而定，不支持组合会抛出异常。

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

- 单一 API 路由 GGUF→llama.cpp、.litertlm→LiteRT-LM，覆盖六大平台
- 无推理服务器与 API key，提示词留在设备上，原生端模型缓存后可离线
- 支持结构化输出、工具调用、LoRA 适配器与嵌入/RAG
- 构建钩子自动下载预编译原生运行时，无需 C++ 工具链

## 适用场景

- Flutter 应用内集成离线聊天与文本生成
- 设备端多模态输入（图像/音频/视频）与 OCR
- 本地嵌入向量检索构建 RAG 应用
- 浏览器内 WebGPU 加载 GGUF 模型（实验性）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Run LLMs on the user's device from Flutter and Dart, with one API.**
> L11: `llamadart` runs GGUF models through llama.cpp and `.litertlm` bundles through
> L16:  Your Flutter or Dart app calls one llamadart API. llamadart routes GGUF models to llama.cpp and .litertlm bundles 

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 92 --> 101
    line [93, 94, 95, 97, 98, 99, 100]
```

2026-12-01 93 → 2026-12-30 100（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5dae0e0d1caf` · [字段定义](../../DATASET.md)*
