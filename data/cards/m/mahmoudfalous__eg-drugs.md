# mahmoudfalous/eg-drugs

⭐ 51 · NOASSERTION · 推送 2026-11-02 · [GitHub](https://github.com/mahmoudfalous/eg-drugs) · [官网](https://eg-drugs-api.mahmoudfalous.workers.dev/) · 个人维护

**面向开发者/健康应用的 27K+ 埃及药品数据库（含 REST API）**

收录 27,617+ 条在埃及市场销售的药品数据，字段含英/阿语商品名、活性成分、厂商、现价与历史价格、条码、GS1 校验标志及阿语用途说明。数据以 CSV、JSON、SQLite（内置索引）和 SQL dump 四种格式发布，SQL 兼容 PostgreSQL/MySQL；另提供托管的免费公开 REST 搜索 API（60 次/分钟限流、CORS 全开），支持分页搜索、按 ID 查询与条码直查。数据集采用 CC BY 4.0 许可，注明归属后可商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27,617+ 条药品记录，含英/阿语名称、活性成分、价格与条码
- 四种数据格式：CSV、JSON、SQLite（预建索引）、SQL dump
- 免费公开 REST API：搜索、按 ID、按条码三种端点，60 请求/分钟
- GS1 条码校验字段与 CC BY 4.0 商用许可

## 适用场景

- 为药房/健康类 App 接入药品搜索与条码查询
- 用 Pandas 加载 CSV 做药品价格数据分析
- 把 SQL dump 导入自有数据库做药品信息管理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A clean, standardized, and continuously updated pharmaceutical database containing **27,617+ drugs marketed in Egypt
> L5: All files are located in the `data/` directory and available in **CSV**, **JSON**, **SQLite**, and **SQL dump** form
> L49: A hosted, sub-10ms REST search API is available at:

## 星数曲线

```mermaid
xychart-beta
    title "mahmoudfalous/eg-drugs 星数(近 15 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 29 --> 53
    line [33, 34, 35, 31, 40, 41, 42, 43, 44, 45, 46, 47, 49, 51, 51]
```

2026-10-29 33 → 2026-12-01 51（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d236a828cefa` · [字段定义](../../DATASET.md)*
