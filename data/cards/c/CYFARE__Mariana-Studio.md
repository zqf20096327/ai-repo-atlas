# CYFARE/Mariana-Studio

⭐ 64 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/CYFARE/Mariana-Studio) · [官网](https://cyfare.net/) · 组织维护

**本地一体化语言模型研发工作室：训练/微调/对话/Agent/导出**

一个本地运行的语言模型研发工作室（AGPL-3.0，Python 3.10+），通过八个工作区共享同一本地 UI：从零训练字节级混合扩散-自回归模型、LoRA/全量微调 Hugging Face 检查点、流式对话、AML/AMP Agent 设计与调度、Agentic IDE、评估及 GGUF/ONNX/safetensors 导出。设备自动按 CUDA→XPU→MPS→CPU 选择，支持 8 GB 消费级 GPU；每项技术附白皮书与 runbook。安装方式为 git clone 后运行 python mariana.py setup，仓库不含预训练检查点。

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

- 训练、微调、对话、Agent、IDE、评估、导出集成在单一本地 UI
- 自动设备选择 CUDA→Intel XPU→Apple MPS→CPU，含按设备混合精度
- 导出 LLaMA 架构 GGUF/ONNX/safetensors，供 llama.cpp/Ollama/ONNX Runtime 运行
- Sprint-DRV、SAINT、AXIOM、NCM、AML/AMP 各附白皮书与 runbook

## 适用场景

- 在小显存 GPU 上从零训练或微调语言模型
- 搭建并调度本地 Agent 流程与 swarm
- 将训练好的模型导出为 GGUF/ONNX 供本地运行时使用
- 在本地工作区中做 Agentic 编码与远程文件夹同步

## 场景标签

`Agent 框架` `多智能体` `微调` `模型训练` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A one-stop research and development studio for language models.
> L33:  Data, training, fine-tuning, chat, agents, IDE, evaluation and deployment behind a single local UI.
> L52: Eight workspaces share one local UI: three ways to get a model, four ways to

## 星数曲线

```mermaid
xychart-beta
    title "CYFARE/Mariana-Studio 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-16", "2026-12-18"]
    y-axis "stars" 57 --> 66
    line [58, 59, 62, 61, 62, 63, 65, 64, 63, 65, 64]
```

2026-11-21 58 → 2026-12-18 64（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e801a89cc687` · [字段定义](../../DATASET.md)*
