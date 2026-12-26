# HoboStank/icecore

⭐ 17 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HoboStank/icecore) · 个人维护

**本地查看 GGUF 模型文件内部的逐层可视化工具**

在本地电脑上打开 GGUF 模型文件并可视化其内部结构：逐层展示张量表、单个神经元的真实权重、文件字节级解码，并可跟随一个词穿过模型、查看路由器实际选中的专家（Live 模式）。内置 llama.cpp 引擎运行对话，并用官方 fit 计算器判断模型是否装得进显存。全部数据仅来自本机文件或实测，无法获取的数值直接标注 unavailable。Windows/Linux 通过 Releases 启动脚本运行，Mac 尚未支持；实测样本仅两台 PC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Live 模式点亮模型生成时路由器实际选中的 MoE 专家
- 字节级展示 GGUF 文件存储与数值舍入步骤
- 首运行下载的三个组件均经 sha256 指纹校验，运行全程离线、仅监听 127.0.0.1
- 比较 LoRA 微调模型与原始基座模型的逐表差异

## 适用场景

- 教学场景中理解 Transformer 层结构与 MoE 路由机制
- 在本地检查自己下载的 GGUF 模型文件的参数表与权重
- 对比微调前后的模型差异
- 评估某个模型文件能否装进本机显卡显存

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: It works with GGUF files: the format used by llama.cpp, Ollama and LM Studio. Llama, Qwen 2 / 2.5 / 3 (and the Qwen
> L37: - the official llama.cpp build for your graphics card: NVIDIA (CUDA), other cards through Vulkan, or the CPU if the
> L98: |Start|your machine (measured) and the models on it, and whether each fits, from llama.cpp's own fit calculator|

## 星数曲线

```mermaid
xychart-beta
    title "HoboStank/icecore 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 18
    line [3, 8, 10, 13, 15, 16, 17, 17]
```

2026-12-09 3 → 2026-12-26 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `cdf3238957fc` · [字段定义](../../DATASET.md)*
