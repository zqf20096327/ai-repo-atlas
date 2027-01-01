# CurvineIO/curvine

⭐ 1,144 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/CurvineIO/curvine) · [官网](https://curvineio.github.io) · 组织维护 · 中文 README

**面向 AI 训练/推理/Agent 的云原生分布式缓存文件系统**

用 Rust 编写的分布式文件系统，在对象存储（S3 及兼容存储、HDFS 等）之上提供完整 POSIX 语义与内存→SSD→HDD 多级分布式缓存。通过 FUSE、S3 网关、Hadoop FileSystem API、Java/Python/Rust SDK 及 Kubernetes CSI 驱动接入，元数据经 Raft 复制。面向 AI 训练 I/O 加速、LLM 推理 KV 缓存、Agent 平台存储及 OLAP/大数据场景，为 CNCF Sandbox 项目，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对象存储上的 POSIX 文件系统，文件与对象路径 1:1 映射
- 内存→SSD→HDD 多级缓存，自动热数据提升与淘汰
- Kubernetes CSI 驱动动态供应，Helm 部署
- 单集群支持 50 亿文件，内置指标与 Web UI

## 适用场景

- 为 GPU 集群缓存训练数据集与 checkpoint
- 给上万有状态 Agent Pod 提供毫秒级 POSIX 工作区
- 跨区域分发模型权重
- 为 StarRocks/Spark 等引擎缓存热数据或提供 shuffle 存储

## 场景标签

 · 领域:AI 基础设施/云原生存储

## 证据(README 行号)

> L28:  Full POSIX semantics on top of object storage, with a built-in multi-tier distributed cache.
> L29:  Built in Rust for AI training, inference, and AI agent platforms.
> L96: |**OLAP acceleration**|Caches hot data for compute-storage separated engines such as StarRocks.|

## 星数曲线

```mermaid
xychart-beta
    title "CurvineIO/curvine 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1093 --> 1148
    line [1097, 1098, 1112, 1114, 1123, 1125, 1126, 1125, 1124, 1127, 1128, 1129, 1130, 1132, 1133, 1138, 1139, 1138, 1139, 1140, 1142, 1144]
```

2026-12-03 1,097 → 2027-01-01 1,144（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e899fe4fce79` · [字段定义](../../DATASET.md)*
