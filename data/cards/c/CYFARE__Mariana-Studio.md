# CYFARE/Mariana-Studio

⭐ 64 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/CYFARE/Mariana-Studio) · [官网](https://cyfare.net/) · 组织维护

**一站式本地语言模型训练、微调与 Agent 开发工作室**

面向语言模型研发的本地一体化工作台：从零训练字节级混合扩散-自回归小模型，微调本地或 Hugging Face 检查点，支持流式聊天、AML/AMP Agent 编排与定时调度、Agentic IDE 编码、评估，并导出 GGUF/ONNX/safetensors。设备选择自动在 CUDA→Intel XPU→Apple MPS→CPU 间切换，定位小显存 GPU；仓库不随附检查点，模型需自行下载或训练。随附 Sprint-DRV、SAINT、AXIOM、NCM 等技术的白皮书与 runbook。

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

- 单一本地 UI 覆盖数据、训练、微调、聊天、Agent、IDE、评估与导出
- 自动 CUDA→XPU→MPS→CPU 设备选择，支持 8 GB 消费级 GPU 训练
- 导出 LLaMA 架构 GGUF、Ollama Modelfile、ONNX 与 safetensors
- 内置 OpenAI 兼容本地 API 与 Agent 画布设计器

## 适用场景

- 在消费级小显存 GPU 上从头训练或微调语言模型
- 本地编排定时运行的 Agent 流程与蜂群
- 将训练好的模型导出后在 llama.cpp/Ollama 中运行
- 在一个工作台内完成模型实验到部署的流程

## 场景标签

`Agent 框架` `微调` `模型训练` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L19: Mariana is a **one-stop research and development studio for language models**.
> L30: - **One workspace** — data, training, fine-tuning, chat, agents, IDE, evaluation
> L87: Device selection is automatic — **CUDA → Intel XPU → Apple MPS → CPU** — with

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `135aa8b9bead` · [字段定义](../../DATASET.md)*
