# ViperEkura/AstrAI

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ViperEkura/AstrAI) · 个人维护 · 中文 README

**轻量 Transformer 训练与推理框架：数据到部署一体化**

基于 PyTorch 的 Transformer 训练与推理框架，将数据准备、模型训练、checkpoint 评估与推理服务整合在同一代码库中，提供 CLI 工具与 Python 组件两条使用路径。训练覆盖预训练、SFT、DPO 与在线 GRPO/PPO，支持 DDP/FSDP 并行、CPU 优化器状态卸载与精度配置；推理支持流式生成、连续批处理与分页 KV 分配，并以 OpenAI/Anthropic 兼容端点对外提供 HTTP 服务。要求 Python 3.12+ 与 PyTorch 2.13.0，demo 需 CUDA，Apache-2.0 许可。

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

- 覆盖数据准备、预训练/SFT/DPO/GRPO/PPO 训练、评估、推理全流程
- 训练目标、数据集、优化器可通过配置选择或在 Python 中扩展
- 提供 OpenAI 与 Anthropic 格式的流式 chat 端点及可选分页 KV/prefix 复用
- 内置 MMLU、HumanEval、MBPP、IFEval 等 checkpoint 评估工具

## 适用场景

- 用自己的数据预训练或微调 Transformer 模型
- 对比不同 checkpoint 的 MMLU/HumanEval 等评测表现
- 启动 HTTP 服务为应用提供流式文本生成
- 修改训练目标或执行后端进行框架扩展实验

## 场景标签

`模型训练` `微调` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: AstrAI is a PyTorch framework for preparing data, training models, evaluating
> L21: CLI tools for running experiments and Python components for custom workflows.
> L35: |**Serving**|Expose OpenAI and Anthropic chat endpoints with streaming responses, or call the Python inference engi

## 星数曲线

```mermaid
xychart-beta
    title "ViperEkura/AstrAI 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-26", "2026-11-27", "2026-12-07"]
    y-axis "stars" 110 --> 114
    line [112, 111, 112, 113, 113]
```

2026-11-07 112 → 2026-12-07 113（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `258192201ff3` · [字段定义](../../DATASET.md)*
