# EpistasisLab/ASAREE

⭐ 11 · HTML · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/EpistasisLab/ASAREE) · 组织维护

**以实验设计方法运行 LLM agent 团队的可视化实验平台**

ASAREE 是一个在可视化协议画布上搭建 agent 流水线并按析因实验设计运行的平台：声明要变化的因子（模型、努力程度、critic 门控等），系统生成全部实验单元、运行每个重复并收集指标。数据集在 agent 间注册、切分与版本化，agent 工具接入 MCP server 以实现端到端可复现。内置统计报告（bootstrap/permutation、Holm 校正）且报告生成不调用 LLM。基于 Motoro 库构建，通过 Docker Compose 部署，需要用户自备 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化画布搭建 agent 流水线并自动物化析因设计
- 每个重复收集指标，比较结果为量化测量
- 数据集注册/切分/版本化，工具经 MCP server 接入保证可复现
- 自动统计报告：p 值、Holm 校正、bootstrap/permutation 区间

## 适用场景

- 对多 agent 流水线做因子级对照实验并量化比较
- 需要可复现的 agent 实验记录与版本追踪
- 为生物信息学任务搭建多 agent 协作分类流程

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: **E**xperimentation — a workbench for running LLM agents as designed
> L12: You build a pipeline of agents on a visual protocol canvas, declare the factors
> L22: which provides the agent runtime, execution patterns, LLM service, and MCP

## 星数曲线

```mermaid
xychart-beta
    title "EpistasisLab/ASAREE 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-17 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `44224e6495a7` · [字段定义](../../DATASET.md)*
