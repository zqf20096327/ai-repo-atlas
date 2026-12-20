# HarvardMadSys/freeinference_agentic_trace

⭐ 24 · Python · 推送 2026-12-10 · [GitHub](https://github.com/HarvardMadSys/freeinference_agentic_trace) · [官网](https://agent-traces.freeinference.org/) · 组织维护

**面向研究者的 Agent 工作负载追踪数据集与论文复现工件**

收录论文《From Requests to Sessions》的数据集与复现工件：16 周内 12,002 个 Agent 会话、约 1.19M LLM 请求与 1.21M 工具调用的追踪数据，涵盖请求时延、模型与匿名化提供方、token 用量、工具定义与调用、前缀哈希等元数据，不含消息与提示词文本。数据托管于 Hugging Face，提供约 108GB 原始 JSONL 与约 9GB Parquet 两种格式，附带下载、转换与论文图表复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12,002 个 Agent 会话 / 209B 输入 token / 1.2M 工具调用的追踪数据
- JSONL（约108GB）与 Parquet（约9GB）两种数据表示
- 附带 prefix-cache 回放与成本仿真、论文图表复现代码
- 数据经匿名化：不发布消息文本、提示词与原始标识符

## 适用场景

- 研究 Agent/LLM 服务工作负载的时延与请求特征
- 复现论文中的分析与图表
- 做 KV-cache 前缀复用相关的仿真实验

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L15: This repository contains the dataset and reproducibility artifacts for
> L29: ## Dataset
> L16: **From Requests to Sessions: A Large-Scale Characterization of Human-Driven Agentic Workloads**.

## 星数曲线

```mermaid
xychart-beta
    title "HarvardMadSys/freeinference_agentic_trace 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 17 --> 25
    line [18, 19, 20, 21, 22, 24, 24]
```

2026-11-21 18 → 2026-12-20 24（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3c7edbbff218` · [字段定义](../../DATASET.md)*
