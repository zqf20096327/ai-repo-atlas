# CYFARE/Mariana-Studio

⭐ 62 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/CYFARE/Mariana-Studio) · [官网](https://cyfare.net/) · 组织维护

**面向 LLM 研究者的一站式本地训练/微调/Agent/IDE 工作室**

Mariana Studio 将语言模型研究流程整合进一个本地 UI：七个工作区覆盖模型发现下载、从零训练与 LoRA/全量微调、AML/AMP Agent 设计与调度、agentic 编码 IDE、评测与导出。核心技术机制包括 Sprint-DRV 单次前向混合训练、面向 8 GB 级消费 GPU 的显存优化、自动 CUDA→XPU→MPS→CPU 设备选择，以及 GGUF/ONNX/safetensors 无损导出。每项技术附带白皮书与 runbook。仓库不带预训练权重，需自备语料训练。AGPL-3.0 许可，Python 3.10+。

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

- 七个工作区共享一个本地 UI：模型获取、训练/微调/Agent/IDE/导出
- Sprint-DRV 训练附带白皮书、runbook 与可复现的实测数据
- 自动设备选择 CUDA → Intel XPU → Apple MPS → CPU，含逐设备混合精度
- 导出 GGUF/ONNX/safetensors，可注册到 Ollama 并提供 OpenAI 兼容本地 API

## 适用场景

- 在小显存消费级 GPU 上从零训练或微调小型语言模型
- 在本地搭建 Agent 流程并用 agentic IDE 编码
- 把训练好的模型导出为 GGUF/ONNX 供 llama.cpp 或 Ollama 运行
- 按白皮书 runbook 复现论文级实验测量

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23: fine-tune local or Hugging Face checkpoints, build and schedule agents, code in
> L33:  Data, training, fine-tuning, agents, IDE, evaluation and deployment behind a single local UI.
> L52: Seven workspaces share one local UI: three ways to get a model, three ways to

## 星数曲线

```mermaid
xychart-beta
    title "CYFARE/Mariana-Studio 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25"]
    y-axis "stars" 61 --> 66
    line [62, 63, 65, 64, 63, 65, 64, 63, 62]
```

2026-11-26 62 → 2026-12-25 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1886882ef74c` · [字段定义](../../DATASET.md)*
