# aadityansha06/vecdb

⭐ 17 · C · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/aadityansha06/vecdb) · 个人维护

**C 语言从零实现的磁盘存储 ANN 向量数据库**

OriginDB 是一个用 C 编写的磁盘存储近似最近邻向量数据库。存储引擎采用零填充磁盘持久化与内存映射文件支持并发读，使用 K-Means IVF 索引做近似检索，训练后的索引序列化到磁盘可在重启后加载。通过基于 epoll 的 TCP 服务器提供 JSON API（/search、/insert、/train、/delete-request），支持按表 API Key 认证、cosine/欧氏距离度量和 TUI/CLI 客户端。核心设计是延迟删除架构：删除请求可经网络提交，但只能由人在服务器本地执行。README 声明尚未可用于生产环境，构建与运行说明在单独的 Deployment-and-Capacity 文档中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 延迟删除架构：删除仅能经人工确认在服务器本地执行
- K-Means IVF 索引，训练结果持久化并在重启后免重训加载
- epoll 事件循环 TCP 服务器，JSON API 与按表 API Key 认证
- 支持 cosine 与 euclidean 两种可插拔距离度量

## 适用场景

- 自托管向量检索服务并要求删除操作脱离 API 权限体系
- 学习 C 语言系统编程、内存管理与高性能服务器实现
- 以向量数据库为载体的系统设计（索引、存储、并发）参考实现

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L8: A custom, high-performance, disk-backed Approximate Nearest Neighbor (ANN) vector database
> L41: - **K-Means IVF Indexing:** Mathematical centroid clustering for fast approximate search.
> L48: - **TCP Server with JSON API:** POST /search, /insert, /train, /delete-request routes over an epoll-based event loo

## 星数曲线

```mermaid
xychart-beta
    title "aadityansha06/vecdb 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-19", "2026-12-31"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-12-01 18 → 2026-12-31 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5b7f83042a8a` · [字段定义](../../DATASET.md)*
