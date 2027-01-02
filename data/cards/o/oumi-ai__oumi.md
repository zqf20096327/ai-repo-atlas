# oumi-ai/oumi

⭐ 9,458 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/oumi-ai/oumi) · [官网](https://oumi.ai) · 组织维护

**开源基础模型全生命周期平台：微调、评测、部署**

Oumi 是一个开源平台，覆盖基础模型的数据准备、训练、评估与部署流程。支持 SFT/LoRA/QLoRA/DPO/GRPO 等训练技术，可训练工具调用型 agent 模型（可执行工具环境 + verl GRPO 强化学习）；通过 vLLM/SGLang 引擎推理服务，或经 `oumi deploy` 部署到专用端点；提供基准评测与多准则 rubric 评审。提供 CLI、Python API 与 oumi-mcp 服务器，可通过 oumi launch 在 AWS/Azure/GCP/Lambda/Modal/Slurm 等平台远程运行任务。README 注明项目处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 训练/微调 10M 到 400B+ 参数模型（SFT、LoRA、QLoRA、DPO、GRPO）
- 工具调用 SFT/DPO、可执行工具环境与基于 verl 的 GRPO 强化学习
- CLI 覆盖 train/evaluate/infer/launch/deploy 全流程
- 云平台远程任务启动（AWS/Azure/GCP/Lambda/Modal/Slurm）

## 适用场景

- 微调 Llama/Qwen/Gemma 等开源模型并生成可复现实验配置
- 训练会调用工具的 agent 模型并用 GRPO 做强化学习
- 用 LLM-as-a-Judge 合成与筛选训练数据
- 在集群或云平台上启动和监控远程训练任务

## 场景标签

`微调` `模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L65: Oumi is a fully open-source platform that streamlines the entire lifecycle of foundation models - from data prepara
> L73: - ⚡️ Serve models efficiently with popular inference engines (vLLM, SGLang), or deploy to dedicated endpoints with 
> L156: **Note:** Oumi is in <ins>beta</ins> and under active development. The core features are stable, but some advanced

## 星数曲线

```mermaid
xychart-beta
    title "oumi-ai/oumi 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9439 --> 9458
    line [9440, 9442, 9443, 9445, 9444, 9445, 9443, 9444, 9446, 9450, 9452, 9456, 9457, 9456, 9456]
```

2026-12-04 9,440 → 2027-01-02 9,456（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2e1ba5d325c7` · [字段定义](../../DATASET.md)*
