# milvus-io/talon

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/milvus-io/talon) · 组织维护

**为大规模数据读取提供的分布式对象存储缓存**

用 Rust 编写的分布式对象存储缓存：不在对象存储前放置按文件计数的元数据数据库，命名空间、文件大小、目录结构均从 S3 key listing 推导，普通文件零元数据记录；协调器无状态、可 active-active 部署。读取路径基于 io_uring 与 sendfile/splice 零拷贝，提供 FUSE 挂载及 Python/Java/C/Rust SDK，附带内置 Web 管理控制台。API 与磁盘布局在 v0.2 仍可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 元数据不随数据量增长：可从对象存储列举起的事实不入库
- S3 客户端可直接读取 Talon 写入的内容，无专有磁盘格式
- io_uring 零拷贝读取路径与按 worker 分片的块缓存
- FUSE 挂载与 Python/Java/C/Rust 多语言 SDK

## 适用场景

- 为模型训练读取对象存储中的训练数据集提速
- checkpoint 写读与 notebook 数据共享
- 跨云读取与 analytics 场景的缓存加速

## 场景标签

 · 领域:存储/数据基础设施

## 证据(README 行号)

> L229: - **Deciding if Talon fits** — Use cases: model
> L230:  training, checkpointing, notebooks and data sharing, cross-cloud reads, and

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/talon 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-11-26 35 → 2026-12-25 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `557422de6334` · [字段定义](../../DATASET.md)*
