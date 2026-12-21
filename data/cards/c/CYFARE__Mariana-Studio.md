# CYFARE/Mariana-Studio

⭐ 63 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/CYFARE/Mariana-Studio) · [官网](https://cyfare.net/) · 组织维护

**面向语言模型开发者的一体化本地研发工作台**

单一本地 UI 内覆盖语言模型研发全流程的八工作区工作台：从零训练字节级混合扩散-自回归模型、对本地或 Hugging Face 检查点做 LoRA/全量微调、流式聊天、AML/AMP Agent 设计与调度、agentic IDE、评测与 GGUF/ONNX/safetensors 导出。每项技术配套白皮书与 runbook；设备自动按 CUDA→XPU→MPS→CPU 选择，面向小显存消费级 GPU；仓库不含预训练检查点，需自行训练。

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

- 训练/微调/聊天/Agent/IDE/评测/导出集成在同一本地 UI 的八工作区
- 自动 CUDA→Intel XPU→Apple MPS→CPU 设备选择与按设备混合精度
- Sprint-DRV/SAINT/AXIOM/NCM/AML-AMP 每项附白皮书、runbook 与实现代码
- 无损导出 GGUF/ONNX/safetensors 并可注册到 Ollama、提供 OpenAI 兼容本地 API

## 适用场景

- 在 8 GB 消费级 GPU 上从零训练或微调小型语言模型
- 本地设计、调度并运行 Agent 流程与 Swarm
- 把训练好的模型导出为 GGUF/ONNX 供本地推理运行时使用
- 在带远程目录同步与 Agent 工具的工作区中做 agentic 编码

## 场景标签

`模型训练` `微调` `Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A one-stop research and development studio for language models.
> L25: ONNX or safetensors — all from one local workspace.
> L33:  Data, training, fine-tuning, chat, agents, IDE, evaluation and deployment behind a single local UI.

## 星数曲线

```mermaid
xychart-beta
    title "CYFARE/Mariana-Studio 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 58 --> 66
    line [59, 62, 61, 62, 63, 65, 64, 63, 65, 64, 63, 63]
```

2026-11-22 59 → 2026-12-21 63（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `c9a1ce03c12b` · [字段定义](../../DATASET.md)*
