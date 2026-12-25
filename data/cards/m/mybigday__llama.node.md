# mybigday/llama.node

⭐ 24 · C++ · 推送 2026-12-24 · [GitHub](https://github.com/mybigday/llama.node) · 个人维护

**llama.cpp 的 Node.js 绑定，在 Node/浏览器中运行 LLM**

llama.cpp 的 Node.js 绑定，API 尽量与 llama.rn 保持一致，通过 npm 包 @fugood/llama.node 分发，面向需要在 Node.js 或浏览器中运行 GGUF 模型的开发者。支持 macOS（Metal）、Windows/Linux（Vulkan/CUDA）与 WebAssembly/WebGPU。功能覆盖文本补全、typed decision 模型、语音识别（ASR）、实验性 TTS 及多模态输入；浏览器版作为可选 wasm 包发布，在 Web Worker 中运行以避免阻塞 UI 线程。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npm 安装，API 与 llama.rn 尽量一致
- 多平台 GPU 加速：Metal/Vulkan/CUDA/WebGPU
- 支持 typed decision、ASR、实验性 TTS 与多模态
- 浏览器 WASM 构建在 Web Worker 中运行

## 适用场景

- 在 Node.js 服务中本地运行 GGUF 模型做文本生成
- 在浏览器中加载并运行模型推理
- 对状态用 decision 模型输出选择/打分
- 用支持模型做语音转文字或实验性语音合成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: An another Node binding of llama.cpp to make same API with llama.rn as much as possible.
> L32: npm install @fugood/llama.node

## 星数曲线

```mermaid
xychart-beta
    title "mybigday/llama.node 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-25"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-26 23 → 2026-12-25 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `71ec47b0917c` · [字段定义](../../DATASET.md)*
