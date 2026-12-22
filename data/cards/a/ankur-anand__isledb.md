# ankur-anand/isledb

⭐ 67 · Go · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/ankur-anand/isledb) · [官网](https://isledb.com) · 个人维护

**给 Go/多语言开发者提供基于对象存储的嵌入式键值数据库**

用 Go 编写的键值数据库，以 Amazon S3、Google Cloud Storage、Azure Blob Storage 或任意 S3 兼容存储（如 MinIO）作为持久化与容量层。架构为单写入者（跨进程加 fencing）加任意数量独立读取进程，读取经本地缓存与可选的区域共享缓存回源对象存储；提供点读、范围扫描、迭代器、快照、TTL、删除及 change feed，压缩与清理可在独立进程运行。可作 Go 库使用，也可通过 writer/reader/maintenance/cache 四个 HTTP 服务供任意语言访问。限制：不支持多键事务、二级索引、查询语言及亚 10 毫秒读后写延迟。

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

- 以对象存储为持久层，单写入者加独立读取进程的架构
- 可选 HTTP 写入/读取/维护/共享缓存四个服务，任意语言可用
- 支持快照、TTL、change feed 与独立压缩进程

## 适用场景

- 写入可批量缓冲、读取需无副本水平扩展的场景
- 以 S3 等对象存储作为数据库持久层的应用
- 需要秒级新鲜度即可的键值存储场景

## 场景标签

 · 领域:数据库/存储

## 证据(README 行号)

> L10: **A key-value database for object storage, written in Go.**
> L30: Use IsleDB as a Go library, or run it as services that any language reaches

## 星数曲线

```mermaid
xychart-beta
    title "ankur-anand/isledb 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-17", "2026-12-22"]
    y-axis "stars" 59 --> 68
    line [60, 61, 64, 66, 67, 67]
```

2026-11-23 60 → 2026-12-22 67（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `526bd95679f2` · [字段定义](../../DATASET.md)*
