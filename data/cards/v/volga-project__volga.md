# volga-project/volga

⭐ 166 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/volga-project/volga) · [官网](https://volgaai.substack.com) · 组织维护

**统一实时数据引擎：一条 SQL 同时支持流式、批式与请求三种执行**

用 Rust、Apache Arrow 与 DataFusion 构建的分布式数据流引擎，一条 SQL 可在流式、批式与请求模式间运行。核心机制是 split-path 请求模式：规划器将数据流图切分为写路径（流式 worker 维护共享状态中的中间结果）与读路径（请求 worker 按需产出最终结果）。提供事件时间水印窗口、Chandy-Lamport 快照恢复、无状态 worker 与可插拔状态后端（内存、Scylla、SlateDB）。安装为 git clone 后 cargo build；批模式、回填与 join 尚在路线图上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条 SQL 支持流式、批式、请求三种执行模式
- split-path 请求模式：写路径与读路径在同一条查询上切分
- 无状态 worker 与可插拔状态后端（内存/Scylla/SlateDB）
- Kubernetes 原生：kubevolga Go operator 与 VolgaPipeline CRD

## 适用场景

- 为风控、支付、推荐等实体中心场景提供流式计算与在线查询
- 同一条 SQL 既做持续流处理又做按键点查
- 在 Kubernetes 上部署分布式数据流管道
- 长窗口连续滑动聚合的在线/离线一致计算

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: That stitch is most painful on entity-centric workloads — fraud, payments, ads, recsys, search, RAG — long per-key 
> L12: **Volga** is a ***split-path dataflow engine***: one SQL can run in **streaming**, **batch** (regular dataflow), or

## 星数曲线

```mermaid
xychart-beta
    title "volga-project/volga 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 162 --> 167
    line [163, 164, 165, 166, 166]
```

2026-11-26 163 → 2026-12-25 166（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `470340fed1c3` · [字段定义](../../DATASET.md)*
