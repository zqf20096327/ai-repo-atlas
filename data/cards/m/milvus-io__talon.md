# milvus-io/talon

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/milvus-io/talon) · 组织维护

**为对象存储提供分布式缓存，元数据不随数据增长**

用 Rust 编写的分布式对象存储缓存，由 coordinator、worker、管理控制台组成。核心机制：可从对象存储 key 列表重建的元数据（命名空间、大小、mtime、目录结构）不落库，普通文件零元数据记录，无 inode 上限与单点；S3 客户端可直接读取其写入内容。读取路径基于 io_uring 与 sendfile/splice 零拷贝，README 给出回环与跨节点两组吞吐数据。提供 FUSE 挂载与 Python/Java/C/Rust SDK、批量预热命令。v0.2 处于 pre-1.0，API 与磁盘布局可能变化；硬链接与 POSIX 锁定被拒绝而非模拟。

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

- 元数据零记录设计：命名空间与目录结构由 S3 key 列表推导，无每文件行数
- 普通 S3 客户端可直接读取 Talon 写入的数据，无专有磁盘格式
- io_uring 零拷贝读路径，提供回环与 25GbE 跨节点成对基准数据
- pjdfstest 99.2% 通过率可一键复现；coordinator 无状态 active-active

## 适用场景

- 模型训练数据与 checkpoint 读取加速
- notebook 场景下的数据共享与跨云读取
- 分析工作负载的 S3 前置缓存

## 场景标签

 · 领域:存储/数据基础设施

## 证据(README 行号)

> L6: **An object-store cache whose metadata does not grow with your data — so there
> L229: - **Deciding if Talon fits** — Use cases: model

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/talon 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-21", "2026-12-08"]
    y-axis "stars" 31 --> 36
    line [32, 34, 35, 35]
```

2026-11-08 32 → 2026-12-08 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f53d01edb094` · [字段定义](../../DATASET.md)*
