# mahmoudfalous/eg-drugs

⭐ 62 · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/mahmoudfalous/eg-drugs) · [官网](https://eg-drugs-api.mahmoudfalous.workers.dev/) · 个人维护

**埃及药品开放数据集：27K+ 条记录含阿/英名称、价格与 REST API**

包含在埃及销售的 27,617 种药品的结构化数据库，字段涵盖英/阿语商品名、活性成分、厂商、现行与历史零售价、条码（含 GS1 校验标志）与用途分类。数据以 CSV、JSON、SQLite、SQL dump 四种格式发布，其中 SQLite 预建索引，SQL dump 兼容 PostgreSQL/MySQL。另提供托管在 Cloudflare Workers 上的免费 REST 搜索 API（60 次/分钟限流、CORS 全开），支持关键词搜索、按 ID 与条码查询。数据集采用 CC BY 4.0 许可，来源为公开药品目录，价格时效性需自行核对官方渠道。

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

- 27,617+ 条药品记录，四种数据格式（CSV/JSON/SQLite/SQL）共享同一 schema
- 免费公共 REST API：搜索、按 ID、按条码查询，60 req/min 限流且 CORS 全开
- SQLite 预建 name/arabic/active/barcode 索引，SQL dump 兼容 PostgreSQL 与 MySQL
- 条码字段附带 GS1 校验位验证标志

## 适用场景

- 为药房或健康管理应用接入药品搜索与条码查询 API
- 用 Pandas 加载 CSV 做药价变化分析
- 把 SQL dump 导入自有数据库建立本地药品检索

## 场景标签

 · 领域:医疗健康/开放数据

## 证据(README 行号)

> L3: A clean, standardized, and continuously updated pharmaceutical database containing **27,617+ drugs marketed in Egypt
> L5: All files are located in the `data/` directory and available in **CSV**, **JSON**, **SQLite**, and **SQL dump** form
> L49: A hosted, sub-10ms REST search API is available at:

## 星数曲线

```mermaid
xychart-beta
    title "mahmoudfalous/eg-drugs 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-28"]
    y-axis "stars" 48 --> 63
    line [49, 51, 53, 54, 55, 56, 57, 58, 59, 60, 62, 62]
```

2026-11-29 49 → 2026-12-28 62（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `902841ec8fb6` · [字段定义](../../DATASET.md)*
