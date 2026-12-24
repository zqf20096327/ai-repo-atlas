# aymen94/NeuronDump

⭐ 26 · Rust · MIT · 推送 2026-11-18 · [GitHub](https://github.com/aymen94/NeuronDump) · [官网](http://aymen.xyz/NeuronDump/) · 个人维护

**检视本地 GGUF 模型内部结构并可裁剪瘦身新 GGUF 的工具**

读取 Ollama、llama.cpp 等本地运行时使用的 GGUF 模型文件，展示层、注意力头、词表、chat template 与权重统计；支持将模型可视化为 2D/3D 图，追踪单个 token 逐层的决策过程（logit lens、注意力热图、神经元激活），并进行实时编辑（缩放、置零、禁词、steering、patching），可将裁剪结果烘焙为仍可在 Ollama/llama.cpp 运行的新 GGUF。提供 CLI 与 Web 界面，Windows/Linux/macOS 有预编译包，也可经 cargo 安装或源码构建；运行模型需启用 trace 特性，运行时架构仅支持 llama/qwen2/qwen3/gemma/phi3 等指定列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 读取任意 GGUF 文件元数据，展示层/头/词表/chat template/权重统计
- token journey：逐层 logit lens、注意力热图与决策分解
- 实时编辑（ablate/steer/ban/patch）并可烘焙新 GGUF，原文件不改
- 双模型 diff 与 Slim 裁剪，输出更小的 GGUF 与 Ollama Modelfile

## 适用场景

- 查看本地模型每层每头的结构与权重统计
- 找出可裁剪的冗余层并生成更小的 GGUF
- 追踪一个 token 在各层如何被逐步选出
- 对比微调前后或不同量化等级的两个模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: NeuronDump reads **GGUF** model files (the format used by **Ollama** and **llama.cpp**) and
> L17: With the `trace` feature it also runs supported models on the CPU, so you can follow a token
> L157: - **Runtime** (`--features trace`: trace, journey, timeline, simulation, sweeps, live edits): `llama`,

## 星数曲线

```mermaid
xychart-beta
    title "aymen94/NeuronDump 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 19 --> 27
    line [20, 22, 23, 24, 25, 26, 26]
```

2026-11-25 20 → 2026-12-24 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b57fd3c114ad` · [字段定义](../../DATASET.md)*
