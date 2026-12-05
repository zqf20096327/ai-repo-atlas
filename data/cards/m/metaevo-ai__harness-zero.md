# metaevo-ai/harness-zero

⭐ 158 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/metaevo-ai/harness-zero) · 组织维护

**把优化过的 agent harness 行为蒸馏进模型权重的训练框架**

提供一套「Agent-as-Harness」蒸馏流程：训练时由 harnessing agent 审查学生在最小 harness（一个 bash 工具+固定系统提示）下的每条回复，按演化出的私有参考 harness 改写，再对审查后轨迹做 SFT（LoRA via Tinker），使行为内化到权重中，部署时仅保留最小 harness。含 rollout、SFT 数据构建、训练三步 CLI，任务集与蒸馏 checkpoint 随仓库发布。面向 agent 研究者，需 Python 3.12–3.13、Docker 沙箱与各模型路由的 API key。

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

- harnessing agent 逐条审查/改写学生回复并收集轨迹
- 从审查轨迹构建 SFT 数据并经 Tinker 做 LoRA 训练
- 随仓库发布 SpreadsheetBench/AppWorld/USPTO 任务集与蒸馏 checkpoint
- rollout 在本地 Docker 沙箱经 Harbor 运行

## 适用场景

- 把外部 harness 带来的 agent 行为固化进模型权重
- 在 SpreadsheetBench、AppWorld、USPTO 任务上复现蒸馏实验
- 基于已有 checkpoint 评估蒸馏后模型在最小 harness 下的表现

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L9: Agent harnesses — the external systems that mediate model–environment interaction — can substantially improve agent 
> L36: 3. **Train & deploy.** SFT on the reviewed trajectories (masking any reviewer-perspective
> L43: uv sync                      # rollout + evaluation

## 星数曲线

```mermaid
xychart-beta
    title "metaevo-ai/harness-zero 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 122 --> 161
    line [133, 125, 139, 141, 143, 144, 145, 146, 145, 146, 147, 149, 151, 152, 154, 155, 156, 157, 158, 158]
```

2026-11-02 133 → 2026-12-05 158（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `633a695f72dc` · [字段定义](../../DATASET.md)*
