# CurvineIO/curvine

⭐ 1,096 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/CurvineIO/curvine) · [官网](https://curvineio.github.io) · 组织维护 · 中文 README

**面向 AI 训练、推理与 Agent 的云原生分布式文件系统**

用 Rust 编写的分布式文件系统，在对象存储（S3 等）之上提供 POSIX 语义，内置内存→SSD→HDD 多层缓存。面向 AI 训练、推理与 Agent 平台场景，定位为 GPU 工作负载与对象存储之间的缓存层。接入方式包括 FUSE 挂载、S3 网关、Hadoop FileSystem API、Java/Python/Rust SDK 与 Kubernetes CSI 驱动；元数据用 Raft 复制，文件与对象路径 1:1 映射。为 CNCF Sandbox 项目，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对象存储之上提供 POSIX 文件系统语义，通过 FUSE 挂载
- 内存→SSD→HDD 多层分布式缓存与自动冷热数据调度
- Kubernetes CSI 驱动动态供给，支持 Helm 部署
- Java/Python/Rust SDK 与 S3 兼容网关多种接入方式

## 适用场景

- 为上万有状态 Agent Pod 提供毫秒级 POSIX 工作区
- 在 GPU 节点旁缓存数据集与 checkpoint 以减少训练 I/O 等待
- 通过缓存跨区域分发模型权重
- 为存算分离的 OLAP 引擎缓存热数据

## 场景标签

 · 领域:AI 基础设施/存储

## 证据(README 行号)

> L24:  The AI-native, cloud-native file system.
> L26:  Built in Rust for AI training, inference, and AI agent platforms.
> L133: - **Storage layer.** Object storage keeps the durable copy: AWS S3, Azure Blob Storage, Google Cloud Storage, Alib

## 星数曲线

```mermaid
xychart-beta
    title "CurvineIO/curvine 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 998 --> 1106
    line [1028, 1032, 1034, 1035, 1034, 1035, 1007, 1056, 1058, 1060, 1064, 1065, 1068, 1071, 1076, 1079, 1084, 1090, 1091, 1093, 1094, 1096, 1097, 1096]
```

2026-10-28 1,028 → 2026-11-30 1,096（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c6cde273a1b5` · [字段定义](../../DATASET.md)*
