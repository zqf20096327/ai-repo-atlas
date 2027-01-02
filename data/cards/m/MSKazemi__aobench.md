# MSKazemi/aobench

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/MSKazemi/aobench) · [官网](https://mskazemi.com/aobench/) · 个人维护

**给研究者评测 HPC 运维 AI agent 的基准框架**

Python 编写的 AI agent 评测框架，针对操作 HPC 系统的 agent：90 个任务（10 类×5 角色）、29 个确定性环境快照（6 个基于真实 Marconi100 数据），用 mock SLURM/遥测/RBAC/文档/设施工具离线运行，不接触真实集群。按 7 个加权维度评分（结果正确性、RBAC 治理、工具使用、grounding、鲁棒性、工作流、效率），权限违规直接判零分，并聚合为 CLEAR 记分卡。除 CLI 外提供 REST、MCP、A2A 三种机器接口；openai/anthropic 适配器需 API key，direct_qa 基线可完全离线运行。项目处于 v0.x 早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 90 任务/29 快照环境，全部离线确定性运行，无需真实集群
- RBAC 权限违规硬失败：越权答对也计零分
- 7 加权维度评分并聚合为 CLEAR 记分卡
- CLI 之外提供 REST、MCP、A2A 三种程序化接口

## 适用场景

- 用同一任务套件跨模型比较 HPC agent 能力
- 检验 agent 是否遵守角色权限并拒绝越权请求
- 针对确定性快照复现并发表可移植的评测结果
- 基于版本化 JSON 规格扩展新任务与环境

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L28: **Benchmark framework for evaluating AI agent systems in High-Performance Computing (HPC) environments.**
> L52: - AOBench (Agent Operations Benchmark) is an open-source Python benchmark framework for evaluating AI agents that o
> L53: - AOBench helps researchers and engineers measure whether an AI agent completes HPC operational tasks — job schedul

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/aobench 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-04 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9762af91fb56` · [字段定义](../../DATASET.md)*
