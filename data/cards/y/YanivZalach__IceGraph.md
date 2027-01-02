# YanivZalach/IceGraph

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/YanivZalach/IceGraph) · [官网](https://yanivzalach.github.io/IceGraph-Site/) · 个人维护

**数据工程师的 Apache Iceberg 元数据调试与可视化平台**

IceGraph 是面向生产环境的 Apache Iceberg 表调试与可视化平台，以只读方式对元数据、快照、manifest、数据文件与删除文件生成层级式交互图，可追踪表演化、提交与 schema 变更历史。固定支持三类后端：Spark Connect 服务器、DuckDB Quack 服务器或本机 PyIceberg catalog，兼容 Iceberg format v1/2/3。提供 Docker、Helm chart、桌面安装包与源码四种运行方式，附 Python 客户端与 CLI、Prometheus 指标、JSON 日志；可选的 Ask AI 助手通过任意 OpenAI 兼容 API 回答表相关问题，默认关闭。无内置认证，需以只读凭证接入生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读接入生产 Iceberg 表，图形化探索快照/manifest/数据与删除文件
- 快照与元数据血缘追踪，覆盖表分支与 schema 变更
- 三种后端：Spark Connect、DuckDB Quack、PyIceberg catalog
- icegraph-client 提供 Python/CLI 脚本访问元数据图

## 适用场景

- 调试生产 Iceberg 表的复杂状态而不改动数据
- 追踪表的快照历史与 schema 演化过程
- 可视化学习 Iceberg 内部元数据结构
- 通过对话式 AI 助手查询表元数据

## 场景标签

 · 领域:数据基础设施/lakehouse 工具

## 证据(README 行号)

> L5: **IceGraph** is an interactive Apache Iceberg debugging and visualization platform that provides a hierarchical, gra
> L122: IceGraph can show an **Ask AI** button on the snapshot selection page and the table pages that answers questions a

## 星数曲线

```mermaid
xychart-beta
    title "YanivZalach/IceGraph 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-23", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-04 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `01aeb82ed890` · [字段定义](../../DATASET.md)*
