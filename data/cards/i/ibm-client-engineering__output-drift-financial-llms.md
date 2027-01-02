# ibm-client-engineering/output-drift-financial-llms

⭐ 19 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/ibm-client-engineering/output-drift-financial-llms) · [官网](https://ibm-client-engineering.github.io/output-drift-financial-llms/) · 组织维护

**面向金融场景 agent 的可复现基准：测量重复运行的决策与执行路径漂移**

DFAH-Bench 是一个金融 AI 研究工件，附可安装的 alpha 版 Python 包 dfah，用于测量工具调用型 agent 多次重复运行时最终决策与可观测执行路径是否保持一致，指标包括决策一致率（DAR）与有序工具名路径一致率（TARseq）。仓库同时提供论文、复现脚本（make reproduce-paper）、v2 保留结果语料和动手实验工作坊。强调可复现性与证据边界：不检查隐藏推理，也不判定正确性、安全或合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DAR/TARseq 双指标测量决策一致与执行路径漂移
- 提供可安装的 dfah 包与 pytest 插件、OpenTelemetry GenAI spans
- make reproduce-paper 离线复现 4,157 episodes 的 v2 分析
- 内置无 API key 的本地冒烟测试与 demo agent

## 适用场景

- 测试已有 tool-using agent 的重复运行稳定性
- 复现或检验金融 agent 基准论文结果
- 区分 agent 提议动作与实际完成调用
- 在本地无模型服务环境下学习基准评测概念

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: DFAH-Bench is a financial AI research artifact and alpha Python package for
> L141: |Measure|Meaning|
> L155: storage, review-load reporting, OpenTelemetry GenAI spans, and a pytest plugin.

## 星数曲线

```mermaid
xychart-beta
    title "ibm-client-engineering/output-drift-financial-llms 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-12-04 20 → 2027-01-02 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cf4dcd18c4ed` · [字段定义](../../DATASET.md)*
