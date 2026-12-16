# CurvineIO/curvine

⭐ 1,127 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/CurvineIO/curvine) · [官网](https://curvineio.github.io) · 组织维护 · 中文 README

**面向 AI 训练/推理/Agent 的对象存储 POSIX 文件系统与分布式缓存**

用 Rust 编写的分布式文件系统，在 S3 等对象存储之上提供完整 POSIX 语义，内置内存→SSD→HDD 多级缓存。通过 FUSE、S3 网关、Hadoop API、Java/Python/Rust SDK 与 Kubernetes CSI 驱动接入；元数据经 Raft 复制，文件与对象路径 1:1 映射。面向 AI 训练、LLM 推理（KV cache 分层）、Agent 平台存储与 OLAP 加速场景。CNCF Sandbox 项目，Apache 2.0 许可，提供 Docker 单节点演示与 Helm 部署。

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

- 对象存储上的完整 POSIX 语义（FUSE 挂载通过 1,129 项 LTP 测试）
- 内存→SSD→HDD 多级分布式缓存，自动热数据提升与淘汰
- Kubernetes CSI 驱动动态供给，毫秒级创建有状态 Agent Pod 卷
- 支持 AWS S3、Azure Blob、GCS、阿里云 OSS、MinIO、HDFS 等后端

## 适用场景

- 给上万个有状态 Agent Pod 提供毫秒级 POSIX 工作区
- 在 GPU 节点旁缓存数据集与 checkpoint 加速 LLM 训练
- 通过缓存跨区域分发模型权重
- 以 POSIX 方式直接读取多模态数据湖与 Lance 数据集

## 场景标签

 · 领域:AI 基础设施/存储

## 证据(README 行号)

> L25:  The AI-native, cloud-native file system.
> L27:  Built in Rust for AI training, inference, and AI agent platforms.
> L36: Object storage is cheap and durable, but AI workloads expect a fast local file system. Curvine sits between the two

## 星数曲线

```mermaid
xychart-beta
    title "CurvineIO/curvine 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1071 --> 1132
    line [1076, 1079, 1084, 1090, 1091, 1093, 1094, 1096, 1097, 1096, 1098, 1097, 1098, 1112, 1114, 1123, 1125, 1126, 1125, 1124, 1127]
```

2026-11-17 1,076 → 2026-12-16 1,127（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3c25a9ca1a42` · [字段定义](../../DATASET.md)*
