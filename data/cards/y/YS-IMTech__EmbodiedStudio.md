# YS-IMTech/EmbodiedStudio

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/YS-IMTech/EmbodiedStudio) · [官网](https://ys-imtech.github.io/projects/EmbodiedStudio/) · 组织维护

**机器人任务基准工具：从规格到评测 MLLM 策略**

Embodied Studio 将机器人任务从简短规格推进到被评测的 MLLM 策略：作者 agent 在模拟器中构建场景、规则与评分，两个独立 critic 审查外观、行为与评分并驱动修复；任务以版本化包（Runtime/Full）保存，可用自然语言编辑。评测环节可接入任意 MLLM 作为策略，在单任务或 RoboCha-40 批量上运行，输出基于量规的分数、多机位回放与每次模型调用的用量记录。提供浏览器 GUI 与 CLI 两种入口，运行于单台 Linux GPU 主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 作者 agent 构建任务 + 两个独立 critic 审查并驱动修复
- 任务以 task.yaml 描述，版本化为 Runtime/Full 包
- 接入任意 MLLM 作为策略，单任务或 RoboCha-40 批量评测
- GUI 与 CLI 调用同一服务并写入同一记录

## 适用场景

- 为机器人为用场景构建可复现的评测任务
- 在模拟器中批量评测多个 MLLM 策略并对比量规分数
- 用自然语言修改已保存任务并保留历史版本
- 回放评测录像并核查每次模型调用记录

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: Embodied Studio takes a robot task from a short specification to an evaluated MLLM policy. An authoring agent build
> L26: - **Evaluation**: run any connected MLLM as the policy on one task or a RoboCha-40 batch, and watch its cameras liv
> L54: - **40 tasks in four capability dimensions**, ten in each:

## 星数曲线

```mermaid
xychart-beta
    title "YS-IMTech/EmbodiedStudio 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7 --> 22
    line [8, 13, 18, 20, 21]
```

2026-12-23 8 → 2026-12-27 21（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5412b89e71db` · [字段定义](../../DATASET.md)*
