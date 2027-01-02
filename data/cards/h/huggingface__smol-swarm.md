# huggingface/smol-swarm

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/smol-swarm) · [官网](https://huggingface.co/HuggingFaceSwarms) · 组织维护

**在 Hugging Face 上训练与评估多智能体 swarm 的配方**

SmolSwarm 提供一套三阶段流程：用 Legion 在 HF Sandboxes 中以基座模型运行 swarm 并收集轨迹、用任务验证器打分过滤协作轨迹、用 TRL 在 HF Jobs 上做 SFT 自蒸馏并发布到 Hub、在 held-out 任务上对比基座与训练后 checkpoint（团队/独立/串行多种编排）。附 SmolSwarm-9B 示例（四个 Qwen3.5-9B 智能体，AoPS Math 与 SmallMath 基准）。任务、模型与训练配置以 YAML 组织；实时运行会产生费用并默认公开发布数据集、轨迹与指标。代码 Apache 2.0，SmallMath 数据受 CC-BY-NC-SA-4.0 约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段流程：收集 swarm 轨迹→自蒸馏 SFT→held-out 评估
- 基于 HF Jobs/HF Sandboxes/Legion/TRL/Trackio 的全托管训练与追踪
- SmolSwarm-9B 示例：4 个训练后智能体匹配 16 个未训练智能体
- 任务、模型与训练设置均以 YAML 配置，支持自定义任务与模型

## 适用场景

- 在开源模型上训练能协作的多智能体团队以降低推理成本
- 复现或扩展 9B 数学 swarm 的 SFT 实验
- 在同一批任务上对比多个 agent checkpoint 的表现

## 场景标签

`多智能体` `微调` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: Train and evaluate your own multi-agent swarm on Hugging Face. Start with a Harbor task dataset and a model that can
> L5: 1. **Collect demonstrations.** Legion runs the base model as a swarm in HF Sandboxes. Grade each agent with the task
> L6: 2. **Self-distill the swarm.** Fine-tune the same base model with TRL on HF Jobs. Publish the checkpoint to the Hub 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/smol-swarm 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 65
    line [15, 31, 36, 47, 51, 52, 55, 56, 57, 60, 61, 61]
```

2026-12-19 15 → 2027-01-02 61（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f108114d44c5` · [字段定义](../../DATASET.md)*
