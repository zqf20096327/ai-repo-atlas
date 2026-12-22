# ViperEkura/AstrAI

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ViperEkura/AstrAI) · 个人维护 · 中文 README

**面向开发者的一体化 Transformer 训练与推理框架**

基于 PyTorch 的训练与推理框架，将数据准备、预训练/SFT/DPO/GRPO/PPO 训练、四阶段评估与推理服务整合在同一代码库中，提供 CLI 工具与 Python 组件两种使用方式。支持 JSON/JSONL 数据分词、loss mask、序列打包与二进制数据集写入；推理侧支持流式生成、连续批处理与 paged KV 分配；服务侧暴露 OpenAI 和 Anthropic 风格的聊天端点。要求 Python 3.12+ 与 PyTorch 2.13.0，演示脚本需要 CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一站式覆盖数据准备、训练、评估、推理与服务五个环节
- 支持预训练、SFT、DPO 及在线 GRPO/PPO 训练目标
- DDP/FSDP 并行与 CP/TP/PP 布局，CPU optimizer-state offload
- 内置 GSM8K、HumanEval、MMLU 等统一评估流程

## 适用场景

- 用自己的数据从头预训练或微调 Transformer 模型
- 对训练各阶段的 checkpoint 做统一评估与对比
- 将训练好的模型以 OpenAI/Anthropic 兼容端点提供 HTTP 服务
- 开发新的训练目标或执行后端

## 场景标签

`微调` `模型训练` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: AstrAI is a PyTorch framework for preparing data, training models, evaluating
> L21: CLI tools for running experiments and Python components for custom workflows.
> L35: |**Serving**|Expose OpenAI and Anthropic chat endpoints with streaming responses, or call the Python inference engi

## 星数曲线

```mermaid
xychart-beta
    title "ViperEkura/AstrAI 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-22"]
    y-axis "stars" 110 --> 114
    line [111, 112, 113, 113]
```

2026-11-23 111 → 2026-12-22 113（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1a73dda9625b` · [字段定义](../../DATASET.md)*
