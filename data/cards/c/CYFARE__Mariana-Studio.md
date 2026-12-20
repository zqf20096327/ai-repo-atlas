# CYFARE/Mariana-Studio

⭐ 63 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/CYFARE/Mariana-Studio) · [官网](https://cyfare.net/) · 个人维护

**语言模型训练/微调/Agent/部署一体化的本地研发工作台**

基于 Python 的本地工作台，通过 python mariana.py 在虚拟环境中完成安装，覆盖数据、训练、微调、聊天、Agent、IDE、评测与部署八个工作区。内置 Sprint-DRV 等自有训练方法并附白皮书与运行手册，支持从零训练字节级混合扩散-自回归模型或微调 Hugging Face 检查点，导出为 GGUF/ONNX/safetensors 供 llama.cpp、Ollama、ONNX Runtime 运行。设备自动按 CUDA→Intel XPU→Apple MPS→CPU 选择，仓库不附带预训练检查点，AGPL-3.0 许可。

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

- 八个工作区共享一个本地 UI：训练、微调、聊天、Agent、IDE、评测与部署
- Sprint-DRV/SAINT/AXIOM/NCM/AML 每项技术附白皮书与运行手册
- 自动 CUDA→XPU→MPS→CPU 设备选择与按设备混合精度
- 无损导出 GGUF/ONNX/safetensors，可直接注册到 Ollama

## 适用场景

- 在 8GB 消费级 GPU 上从零训练小型语言模型
- 对本地或 Hugging Face 检查点做 LoRA/全量微调
- 构建并调度本地 Agent 流程与 agentic 编码
- 导出模型到 llama.cpp/Ollama/ONNX Runtime 运行

## 场景标签

`模型训练` `微调` `推理引擎` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A one-stop research and development studio for language models.
> L33:  Data, training, fine-tuning, chat, agents, IDE, evaluation and deployment behind a single local UI.
> L52: Eight workspaces share one local UI: three ways to get a model, four ways to

## 星数曲线

```mermaid
xychart-beta
    title "CYFARE/Mariana-Studio 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 57 --> 66
    line [58, 59, 62, 61, 62, 63, 65, 64, 63, 65, 64, 63, 63]
```

2026-11-21 58 → 2026-12-20 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `175d869065a1` · [字段定义](../../DATASET.md)*
