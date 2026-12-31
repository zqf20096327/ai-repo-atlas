# aws-samples/sample-aws-genai-db-modernizer

⭐ 15 · Python · MIT-0 · 推送 2026-12-22 · [GitHub](https://github.com/aws-samples/sample-aws-genai-db-modernizer) · [官网](https://aws-samples.github.io/sample-aws-genai-db-modernizer/) · 组织维护

**帮数据库团队评估查询如何迁移到 AWS 专用引擎**

读取关系型数据库的 schema 与查询统计，对每类查询模式在 DynamoDB、DocumentDB、Aurora、OpenSearch、ElastiCache 等专用引擎上打分并分配落点，生成目标 schema 设计、分波迁移路线图与成本估算，输出高管报告 PDF、工程报告与 JSON 数据。引擎分配为确定性打分而非模型决定，可复现可审计；模型仅用于写 schema 设计与执行摘要。通过 Claude Code 会话运行 `/modernize`，无 Claude Code 时可用 `--llm-mode none` 的纯脚本路径。采样脚本只读、不写入行数据。作者声明为示例项目，生产使用需自行审查测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于真实 schema 与查询统计对每条查询按专用引擎打分并落位
- 引擎分配为确定性打分，可审计、结果可复现
- 提供 PostgreSQL/MySQL/MariaDB/SQL Server/Oracle 的只读采集脚本
- 无模型模式可运行全流程（跳过 schema 设计，摘要为固定文本）

## 适用场景

- 评估应用重构后各查询应落在哪个 AWS 专用数据库
- 生成分波迁移路线图与目标 schema 设计
- 用高管报告与成本估算向管理层汇报现代化方案

## 场景标签

 · 领域:数据库/云迁移工具

## 证据(README 行号)

> L21: You need Python 3.12+, uv and Claude Code. Node 22 is optional: with it, a local UI opens next to the chat. The ass
> L88: **Database Modernizer Assessment answers these questions using your real workload.** It scores every query against 
> L91: - **Targets:** DynamoDB, DocumentDB, Aurora PostgreSQL and Aurora MySQL own queries; ElastiCache can sit in front a

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/sample-aws-genai-db-modernizer 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-18", "2026-12-31"]
    y-axis "stars" 14 --> 17
    line [15, 16, 15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `29cb7a4a3077` · [字段定义](../../DATASET.md)*
