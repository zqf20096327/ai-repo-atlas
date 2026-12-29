# ManishButler/lancedb

⭐ 437 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ManishButler/lancedb) · [官网](https://manishbutler.github.io/lancedb/) · 个人维护

**LanceDB 在 Windows 10/11 上的参考页：本地向量检索工作流访谈**

面向 Windows 10/11 用户的 LanceDB 参考页面，以机器学习工程师访谈形式呈现本地向量数据库的日常使用：create_table 建显式 schema、批量导入 embeddings、create_index 建 ANN 索引并对照暴力扫描测 recall、filtered vector query 做相似度检索、表压缩与快照导出随桌面应用交付、版本化 checkout 支持回滚。声明非官方、不受项目维护者背书，内容为个人观点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量相似度与 SQL 风格 where 子句结合的过滤查询
- create_index 建 ANN 索引并对照暴力扫描测量 recall
- 表压缩与快照目录导出，用于随应用交付
- 版本化表 checkout 支持回滚

## 适用场景

- 为小团队构建本地语义搜索工具
- 把嵌入检索功能打包进桌面应用
- 学习 LanceDB 的 schema 设计与索引调优经验

## 场景标签

`语义搜索` `向量数据库` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L3:  Status Active&nbsp;&nbsp;Windows 10 | 11&nbsp;&nbsp;Type Reference&nbsp;&nbsp;License MIT&nbsp;&nbsp;Release 2026
> L19: A machine learning engineer who builds local semantic search tools for small teams has used Lancedb for about two y
> L59: Lancedb is a trademark of its respective owner. This interview reflects one practitioner's opinions on local vector

## 星数曲线

```mermaid
xychart-beta
    title "ManishButler/lancedb 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 6 --> 476
    line [45, 183, 259, 375, 437, 437]
```

2026-12-24 45 → 2026-12-29 437（+392）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5a32a4b9a467` · [字段定义](../../DATASET.md)*
