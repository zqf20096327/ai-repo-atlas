# swaroop-kaza/knowledge_graphs

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/swaroop-kaza/knowledge_graphs) · 个人维护

**把多源数据构建为可溯源知识图谱的库与基准**

将表格、数据库、JSON、日志、邮件、PDF 与纯文本等常见数据转化为知识图谱，每条事实可追溯到源文件中的具体位置。仓库含研究目录、库实现与基准测试三部分：汇集约 5 万研究来源，将各方法在同一契约下实现并实测；全部在本机运行，使用本地模型与本地图数据库（Neo4j）。通过 make 命令安装、体检并从样例数据快速建图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实级溯源：每条图谱事实可定位到源数据的具体位置
- 多源输入：表格、数据库、JSON、日志、邮件、PDF 与文本
- 同契约实现的复现基准并输出报告
- 全本地运行：本地模型与本地图数据库

## 适用场景

- 把业务表格或文档批量构建为可溯源知识图谱
- 在不同数据上复现并对比知识图谱构建方法的基准结果
- 离线环境下用本地模型与 Neo4j 建图与查询

## 场景标签

`知识图谱` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: This repository turns ordinary data (spreadsheets, databases, JSON, logs, emails, PDFs and plain text) into knowledg
> L9: The three parts of the repository: research becomes a catalog and the atlas; the library turns data into graphs; ben

## 星数曲线

```mermaid
xychart-beta
    title "swaroop-kaza/knowledge_graphs 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-18 14 → 2027-01-02 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1469756c627d` · [字段定义](../../DATASET.md)*
