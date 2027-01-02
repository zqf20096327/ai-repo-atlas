# FujitsuResearch/OneCompression

⭐ 777 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/FujitsuResearch/OneCompression) · [官网](https://fujitsuresearch.github.io/OneCompression/) · 组织维护

**面向开发者的 LLM 量化压缩工具包，一行命令自动压缩模型**

OneComp 是富士通研究院发布的 Python 包，用于 LLM 后训练量化压缩：自动检测 GPU VRAM、按层选择位宽、以误差传播方式量化并保存。提供 QEP、LPCD、AutoBit（ILP 位宽分配）、JointQ、MDBF（亚 1-bit）、块级/全局蒸馏、LoRA 微调后处理、旋转预处理等方法；支持 GGUF 导出至 llama.cpp/Ollama、OpenVINO 导出、vLLM 插件服务及 HPC Web 仪表盘。通过 pip 或 uv 从源码安装，CPU、CUDA 与 macOS MPS 均可运行，vLLM 服务需 Linux+NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行命令自动检测 VRAM 并完成逐层量化、评估与保存
- QEP/LPCD/AutoBit/JointQ/MDBF 等多种 PTQ 量化方法
- GGUF v3 导出（llama.cpp/Ollama）与 OpenVINO IR 导出
- 内置 vLLM 插件可服务量化后的模型

## 适用场景

- 在有限显存下将开源 LLM 量化到指定位宽
- 把量化模型导出为 GGUF 在 llama.cpp/Ollama 本地运行
- 量化后用 LoRA 微调恢复精度或注入领域知识

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Fujitsu One Compression (OneComp) is a Python package for LLM compression.
> L36: - **vLLM Plugin Integration**: Serve OneComp-quantized models with vLLM via built-in plugins for DBF and Mixed-GPTQ

## 星数曲线

```mermaid
xychart-beta
    title "FujitsuResearch/OneCompression 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 413 --> 811
    line [446, 447, 448, 450, 454, 459, 739, 757, 758, 768, 769, 771, 772, 773, 775, 776, 777, 778, 775, 776, 777, 777]
```

2026-12-04 446 → 2027-01-02 777（+331）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8056e7227662` · [字段定义](../../DATASET.md)*
