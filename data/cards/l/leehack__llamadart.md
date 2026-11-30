# leehack/llamadart

⭐ 93 · Dart · MIT · 推送 2026-11-29 · [GitHub](https://github.com/leehack/llamadart) · [官网](https://llamadart.leehack.com) · 个人维护

**Dart/Flutter 端侧 LLM 推理包：统一 API 跑 GGUF 与 LiteRT-LM**

一个 Dart package，通过统一 API 在 Android、iOS、macOS、Linux、Windows 和 Web 上运行本地模型：GGUF 走 llama.cpp，.litertlm 走 LiteRT-LM。提供流式对话与文本生成、结构化 JSON 输出、工具调用、嵌入、重排、多模态输入、语音识别与合成、文本生成图像（Preview）与 LoRA 适配器。包构建钩子自动解析原生运行时归档，消费者无需本地 C++ 工具链。Web 支持为实验性，依赖 WebGPU bridge，且需要 COOP/COEP 头以启用多线程核心。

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

- 统一 Dart API 路由两种模型格式（GGUF/llama.cpp 与 .litertlm/LiteRT-LM）
- 流式生成、结构化 JSON、工具调用、嵌入与重排序
- 语音转文本、文本转语音与文本生成图像（原生平台）
- 运行时 LoRA 适配器、能力检查与观测钩子

## 适用场景

- 在 Flutter 应用中离线运行本地大模型对话
- 端侧实现语音识别与语音合成
- 移动端部署多模态输入与本地图像生成
- 浏览器内通过 WebGPU 运行 GGUF 模型

## 场景标签

`推理引擎` `语音识别` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: `llamadart` is a Dart package for on-device inference. It runs GGUF models
> L49: All five engine types implement `LlamadartEngine<C extends EngineCapabilities>`
> L149: `LlamaBackend()` routes by model file type. After a model loads,

## 星数曲线

```mermaid
xychart-beta
    title "leehack/llamadart 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-27", "2026-11-30"]
    y-axis "stars" 77 --> 94
    line [78, 79, 81, 78, 88, 91, 92, 93, 93]
```

2026-10-28 78 → 2026-11-30 93（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ac0dd43d86f9` · [字段定义](../../DATASET.md)*
