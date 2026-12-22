# NetX-lab/NetOpsBench

⭐ 38 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/NetX-lab/NetOpsBench) · [官网](https://netx-lab.github.io/NetOpsBench/) · 组织维护 · 中文 README

**网络故障排查 agent 的可复现基准测试场**

NetOpsBench 是面向 agentic 网络故障排查的开源基准竞技场：在 SONiC-VS 与 Containerlab 构建的可复现实时拓扑上运行带标注的故障场景，接入任意排查 agent，由统一评估器从检测、定位、效率与工具使用维度打分，结果发布到公共排行榜。提供 SDK 的 run_scenario/run_suite Python API、MCP 观测工具与可扩展故障用例库。面向研究者和工程师，用于在相同运维基准上比较 LLM、符号、启发式或混合排查策略。运行时要求 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可复现故障场景运行于 SONiC-VS / Containerlab 实时拓扑
- 统一评估器覆盖检测、定位、效率与工具使用维度
- 提供 Python SDK（run_scenario/run_suite）与自建 agent 接入接口
- 覆盖 XS 至 Xlarge/K18 多规模拓扑与标准 ground truth 标注

## 适用场景

- 在同一基准上比较不同网络故障排查 agent 策略
- 评测 LLM-backed 排查 agent 的定位准确率与 token 效率
- 构建并回归验证自己的排查工作流

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: NetOpsBench is an open benchmark arena for agentic network troubleshooting — run reproducible fault scenarios on li
> L30: NetOpsBench provides: (1) an interactive and realistic environment mimicking production networks, with common traci
> L32: It is built for researchers and engineers who want to compare LLM-backed, symbolic, heuristic, or hybrid troublesho

## 星数曲线

```mermaid
xychart-beta
    title "NetX-lab/NetOpsBench 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-23 36 → 2026-12-22 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8218cb64f4a3` · [字段定义](../../DATASET.md)*
