# IluvatarLabs/actuator

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/IluvatarLabs/actuator) · [官网](https://iluvatarlabs.com/actuator/docs/quickstart/) · 组织维护

**在自有硬件上后训练、评估并导出开源权重大模型的工具链**

Actuator 面向需要在本地 GPU/Apple Silicon 上后训练开源模型的用户：支持 SFT（LoRA/QLoRA/全权重/packed-GGUF 三档流式）、Vision SFT、DPO/KTO/ORPO/SimPO、GRPO 与 Async RL、蒸馏、嵌入与重排序训练等多种方法；每次训练默认在保留集上逐行对比基线与训练后模型，生成 Before/After Verdict 并做重复循环与干净结尾检查。工作流可通过 CLI、Python SDK、YAML recipe 或 Studio 可视化管线运行，导出 GGUF/Ollama/vLLM 量化/MLX/HF 合并权重/LoRA 适配器。核心为 Apache-2.0，Studio 为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SFT/DPO/GRPO/蒸馏等多方法训练，自动适配硬件并输出 Before/After Verdict
- 多引擎支持：默认 CUDA/Triton/FSDP2、Apple Silicon MLX、trl、unsloth
- 导出 Dynamic GGUF、Ollama、vLLM 量化（FP8/NVFP4/W4A16）、MLX、HF 权重与 LoRA
- 提供桌面安装包（macOS/Windows/Linux）、Web UI、CLI、Python SDK 与 MCP server

## 适用场景

- 在自有 8-24GB 消费级 GPU 或 Apple Silicon 上微调开源模型
- 训练后用保留集对比评估基线与微调模型并设 CI 回归门禁
- 将微调模型导出为 GGUF/Ollama/vLLM 格式用于本地部署
- 通过 Colab 免费 GPU 体验 QLoRA SFT、GRPO 数学推理等教程

## 场景标签

`微调` `模型量化` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  Post-train, evaluate, and export open-weight models on your own hardware.
> L76: |**Training methods**|SFT (LoRA, QLoRA, full weights, packed-GGUF 3-tier streaming), Vision SFT, DPO, KTO, ORPO, Si
> L102: Every workflow in Actuator can run from a plain YAML recipe or be assembled from ordered pipeline blocks (`steps:`

## 星数曲线

```mermaid
xychart-beta
    title "IluvatarLabs/actuator 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `591663445ece` · [字段定义](../../DATASET.md)*
