# guruvaidev/avaloka

⭐ 150 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/guruvaidev/avaloka) · [官网](https://www.avaloka.ai) · 组织维护

**数据科学多智能体平台：从原始数据到模型训练与部署**

由 planner、profiler、coder、validator、executor、trainer、visualizer 等十二个角色组成的 AI 智能体团队：用户以自然语言提问，系统采样数据、生成并验证 Python 代码、执行分析、训练模型并输出报告与溯源文件。CLI 可在本地无模型无 API key 离线运行；完整平台提供 web UI、API、Ray（KubeRay）与 Kubernetes 部署。模型可自选多家提供商或本地运行，结果需通过基线校验与声明核验后方可呈现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十二角色智能体团队：规划、剖析、编码、验证、执行、训练、可视化
- Integrity/Evaluation/Claim Verifier 三层证据核验，Claim Verifier 无 LLM 参与
- CLI 本地离线运行，无需 API key；支持 CSV/Parquet/Excel/JSON/XML/ORC/Avro 等格式
- 规划/编码/可视化可各自使用不同提供商并自动回退

## 适用场景

- 用自然语言对 CSV 数据集提问并获得可复现的分析报告
- 训练分类模型并要求其胜过平凡基线后才输出
- 在自有 Kubernetes/Ray 集群上运行分析与模型训练
- 连接 PostgreSQL/MySQL/S3 等既有数据源做跨源分析

## 场景标签

`多智能体` `模型训练` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L10: **A team of specialist AI agents that takes a dataset from raw rows to a served
> L21: language. A team of agents — planner, profiler, coder, validator, executor,
> L63: - **A laptop is enough.** The CLI runs a statistics-grounded analysis on your

## 星数曲线

```mermaid
xychart-beta
    title "guruvaidev/avaloka 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 3 --> 163
    line [16, 18, 90, 106, 121, 132, 136, 139, 140, 142, 143, 147, 148, 149, 150, 149, 150, 149, 150, 150]
```

2026-11-07 16 → 2026-12-07 150（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `07bec9654408` · [字段定义](../../DATASET.md)*
