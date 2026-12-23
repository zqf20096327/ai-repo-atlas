# CYFARE/Mariana-Studio

⭐ 63 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/CYFARE/Mariana-Studio) · [官网](https://cyfare.net/) · 个人维护

**本地一体化语言模型研发工作室：训练、微调、Agent、IDE 与导出**

以单一本地 UI 组织七个工作区的语言模型研发环境，覆盖模型下载、从零训练与微调、Agent 设计与调度、Agentic IDE 编码、评测与 GGUF/ONNX/safetensors 导出。训练技术（Sprint-DRV、SAINT、AXIOM、NCM、AML/AMP）各配白皮书与 runbook。设备选择按 CUDA → Intel XPU → Apple MPS → CPU 自动切换，支持 8 GB 消费级 GPU 的低显存训练路径。通过 git clone 源码安装，仓库不附带任何 checkpoint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个工作区共享一个本地 UI：训练、微调、Agent、IDE、部署一体化
- 自动设备选择 CUDA/XPU/MPS/CPU，带每设备混合精度
- 导出 LLaMA 架构 GGUF/ONNX/safetensors，供 llama.cpp/Ollama/ONNX Runtime 使用
- 五项训练技术各附白皮书、runbook 与实现代码

## 适用场景

- 在单张小显存消费级 GPU 上训练或微调语言模型
- 把训练好的模型导出为 GGUF/ONNX 供本地推理运行时使用
- 在一个工作台里设计、调试与调度 agent 流程
- 通过 SSH/SFTP 远程文件夹做 agentic 编码开发

## 场景标签

`Agent 框架` `模型训练` `微调` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L33:  Data, training, fine-tuning, agents, IDE, evaluation and deployment behind a single local UI.
> L45:  Lossless AR export to GGUF, ONNX and safetensors, ready for llama.cpp, Ollama or ONNX Runtime.
> L70: |💻|**IDE**|Agentic coding in project workspaces with skills, diagnostics, snapshots, revert and Ask/Edit/Auto modes

## 星数曲线

```mermaid
xychart-beta
    title "CYFARE/Mariana-Studio 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 60 --> 66
    line [62, 61, 62, 63, 65, 64, 63, 65, 64, 63, 63]
```

2026-11-24 62 → 2026-12-23 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `afca7d3ed7db` · [字段定义](../../DATASET.md)*
