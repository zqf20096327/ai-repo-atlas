# totalhack/zillion

⭐ 209 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/totalhack/zillion) · 个人维护

**多数据源语义层分析库，支持自然语言问答报表**

基于 SQLAlchemy Core 的数据建模与分析工具：将多个 SQL 及文件类数据源组合为语义仓库，用户以 metrics/dimensions 声明报表即可自动生成并执行 SQL（含 drill-across 跨源查询），结果合并入 DataFrame，支持上卷、透视、公式与滚动/累计/排名等变换。另提供 agentic 问答流程，从自然语言规划并执行报表并返回数据与分析摘要，该流程需安装 agent extra 及 OpenAI API key。项目处于 alpha 阶段，不支持多对多关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语义层自动生成 SQL，跨多数据源执行报表并合并结果
- 支持从 CSV/XLSX/JSON/HTML/Google Sheet 快速建仓
- 自然语言 agentic 问答：规划报表、执行并返回数据与摘要
- 支持雪花/星型模型、连接关系推断与多级上卷透视

## 适用场景

- 不写 SQL 对多个数据库做联合指标分析
- 用自然语言向数据仓库提问并获得报表与摘要
- 为现有数据库快速搭建语义层供报表 API 使用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: `Zillion` is a data modeling and analytics tool that allows combining and
> L14: database infrastructure via SQLAlchemy Core. `Zillion` also includes an agentic
> L182: The agentic question workflow requires the `agent` extra and an OpenAI API key.

## 星数曲线

```mermaid
xychart-beta
    title "totalhack/zillion 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 207 --> 210
    line [208, 209, 209]
```

2026-12-02 208 → 2026-12-31 209（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `168c67d33e71` · [字段定义](../../DATASET.md)*
