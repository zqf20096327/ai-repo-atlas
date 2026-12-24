# ViperEkura/AstrAI

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ViperEkura/AstrAI) · 个人维护

**轻量 Transformer 训练与推理框架：数据准备到服务一站式**

基于 PyTorch 的 Transformer 框架，覆盖数据准备（JSON/JSONL 分词、loss mask、序列打包）、训练（预训练、SFT、DPO、在线 GRPO/PPO）、并行优化（DDP/FSDP、CP/TP/PP、CPU 优化器状态卸载）、推理（流式生成、连续批处理、paged KV）与服务（OpenAI/Anthropic 兼容聊天端点），并内置四阶段评测。提供 CLI 与 Python 组件两种使用方式。要求 Python 3.12+ 与 PyTorch，demo 需 CUDA；支持 Docker 部署。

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

- 支持预训练、SFT、DPO 与在线 GRPO/PPO 训练
- 推理支持流式输出、连续批处理与 paged KV 分配
- 提供 OpenAI 与 Anthropic 兼容聊天端点
- 内置 GSM8K/HumanEval/MMLU 等四阶段统一评测

## 适用场景

- 在自己的数据上训练或微调 Transformer 模型
- 启动 HTTP 服务对外提供聊天推理接口
- 对训练检查点做统一的多基准评测
- 开发自定义训练目标或执行后端

## 场景标签

`模型训练` `微调` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: AstrAI is a PyTorch framework for preparing data, training models, evaluating
> L21: CLI tools for running experiments and Python components for custom workflows.
> L35: |**Serving**|Expose OpenAI and Anthropic chat endpoints with streaming responses, or call the Python inference engi

## 星数曲线

```mermaid
xychart-beta
    title "ViperEkura/AstrAI 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-24"]
    y-axis "stars" 110 --> 114
    line [111, 112, 113, 113]
```

2026-11-25 111 → 2026-12-24 113（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `91410cdf3ba2` · [字段定义](../../DATASET.md)*
