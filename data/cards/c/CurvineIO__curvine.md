# CurvineIO/curvine

⭐ 1,139 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/CurvineIO/curvine) · [官网](https://curvineio.github.io) · 组织维护 · 中文 README

**面向 AI 训练与推理的云原生分布式文件系统**

用 Rust 编写的分布式文件系统，在对象存储之上提供完整 POSIX 语义，内置内存→SSD→HDD 多级分布式缓存。通过 FUSE、S3 网关、Hadoop FileSystem API、Java/Python/Rust SDK 与 Kubernetes CSI driver 提供访问；元数据经 Raft 复制，文件与对象路径 1:1 映射，缓存失效时数据仍可从对象存储直接读取。支持单集群 50 亿文件规模，提供 Docker 单节点脚本、Helm charts 与源码构建三种部署方式，为 CNCF Sandbox 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对象存储之上的 POSIX 文件系统（FUSE 通过 1,129 项 LTP 测试）
- 内存→SSD→HDD 多级缓存，自动热点提升与逐出
- Kubernetes CSI driver 动态供给，卷创建仅是 mkdir
- 文件与 S3 对象路径 1:1 映射，可脱离系统直接读取

## 适用场景

- 为上万个有状态 agent pod 提供毫秒级 POSIX 工作区
- 在 GPU 节点旁缓存训练数据集与 checkpoint
- 通过缓存跨区域分发模型权重
- 为 StarRocks 等存算分离引擎缓存热数据

## 场景标签

 · 领域:AI 基础设施/存储

## 证据(README 行号)

> L27:  The AI-native, cloud-native file system.
> L28:  Full POSIX semantics on top of object storage, with a built-in multi-tier distributed cache.
> L38: Object storage is cheap and durable, but AI workloads expect a fast local file system. Curvine sits between the two

## 星数曲线

```mermaid
xychart-beta
    title "CurvineIO/curvine 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1089 --> 1143
    line [1093, 1094, 1096, 1097, 1096, 1098, 1097, 1098, 1112, 1114, 1123, 1125, 1126, 1125, 1124, 1127, 1128, 1129, 1130, 1132, 1133, 1138, 1139]
```

2026-11-26 1,093 → 2026-12-25 1,139（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d50086fc05a4` · [字段定义](../../DATASET.md)*
