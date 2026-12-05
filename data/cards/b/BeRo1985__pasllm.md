# BeRo1985/pasllm

⭐ 110 · Pascal · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/BeRo1985/pasllm) · 个人维护

**面向本地运行 LLM 的纯 Object Pascal 推理引擎**

以纯 Object Pascal 实现的本地 LLM 推理引擎，无需 Python 与外部依赖，兼容 Delphi ≥11.2 与 FreePascal ≥3.3.1。支持 Llama、Qwen、Phi、Gemma、Mixtral 等多种架构，提供自研 Q4*NL 等 4/8 位量化格式；推理可在 CPU、Vulkan 设备或 Apple Metal 上运行，并支持将部分 transformer 层放在 GPU、其余放在 CPU 的分层放置。提供 CLI 与 FMX/VCL/LCL 桌面聊天应用，可直接读取 Hugging Face SafeTensors 目录与 GGUF 文件，部分模型无需转换直接加载。预量化模型托管在外部网盘，需放入 bin/models/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Object Pascal 实现，推理无 Python 与外部依赖
- CPU / Vulkan / Metal 三种后端，支持 GPU-CPU 分层放置
- 自研 Q40NL/Q41NL/Q42NL/Q43NL 4 位量化格式
- CLI 与桌面 GUI（FMX/VCL/LCL）双形态，支持文本、图像与音频输入

## 适用场景

- 在无 Python 环境的 Pascal/Delphi 项目中嵌入本地 LLM 推理
- 用 CLI 对本地 GGUF 或 SafeTensors 模型做文本/图像/音频生成
- 在桌面端通过 Vulkan 或 Metal 后端运行聊天对话

## 场景标签

`聊天机器人` `推理引擎` `模型量化` · 领域:对话与助手

## 证据(README 行号)

> L7: A high-performance Large Language Model inference engine written in pure Object Pascal.
> L11: PasLLM is a native Pascal implementation for running LLMs locally with optimized quantization and inference capabil
> L13: Inference runs on the CPU, on a Vulkan compute device, or on an Apple GPU through Metal. The graph planner can plac

## 星数曲线

```mermaid
xychart-beta
    title "BeRo1985/pasllm 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-12-05"]
    y-axis "stars" 105 --> 111
    line [108, 106, 109, 110, 110]
```

2026-11-02 108 → 2026-12-05 110（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f40e4f07da69` · [字段定义](../../DATASET.md)*
