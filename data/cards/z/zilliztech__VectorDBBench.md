# zilliztech/VectorDBBench

⭐ 1,207 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/zilliztech/VectorDBBench) · [官网](https://zilliz.com/vector-database-benchmark-tool) · 组织维护

**面向开发者的向量数据库性能与性价比基准测试工具**

VectorDBBench 是一个向量数据库基准测试工具，除展示主流向量数据库与云服务的测试结果外，用户可通过可视化界面或命令行自行运行基准、复现结果并测试新系统，输出性能与成本效益对比报告。支持插入、向量搜索、过滤搜索与全文检索等可复现工作负载，内置 SIFT、GIST、Cohere、OpenAI 等数据集，并可运行托管于 Hugging Face 的注册数据集。按数据库客户端以 pip extras 形式安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供可视化界面发起基准并查看对比结果报告
- 针对云服务输出成本效益（cost-effectiveness）报告
- 覆盖插入、向量/过滤/全文搜索的可复现工作负载
- 支持数十种数据库客户端，经 pip extras 按需安装

## 适用场景

- 为项目选型时对比多个向量数据库或云服务的性能与成本
- 复现官方 leaderboard 上的基准结果
- 对新上线或自研的向量检索系统跑标准工作负载测试
- 用 Hugging Face 注册数据集测试不同语料规模与维度

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: VDBBench is not just an offering of benchmark results for mainstream vector databases and cloud services, it's your 
> L12: VectorDBBench provides repeatable workloads for insertion, vector search,
> L67: |Optional database client|install command|

## 星数曲线

```mermaid
xychart-beta
    title "zilliztech/VectorDBBench 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1195 --> 1208
    line [1199, 1196, 1201, 1203, 1202, 1203, 1202, 1201, 1202, 1201, 1202, 1203, 1204, 1205, 1206, 1207, 1207]
```

2026-11-02 1,199 → 2026-12-05 1,207（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `61bebb2157c8` · [字段定义](../../DATASET.md)*
