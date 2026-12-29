# datadrivenconstruction/OpenConstructionEstimate-DDC-CWICR

⭐ 320 · HTML · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionEstimate-DDC-CWICR) · [官网](https://datadrivenconstruction.io/) · 组织维护

**面向 AI Agent 的多语言建筑成本数据库：55K+ 分项与语义检索**

按国家组织的建筑工项、构件与资源成本数据库：9 个国家级成本库（含 30 语言/市场版本），55,719 条工项、85 字段结构化模式，提供 parquet/xlsx/csv 格式与预计算向量快照（Qdrant，11 语言集合）。配套 4 个 n8n 工作流，从文本、照片/PDF 或 CAD/BIM 模型输入生成造价估算；另提供免费 REST 检索 API 与多语言代码示例。数据为 CC BY-NC 4.0，代码 Apache-2.0，并另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55,719 条工项、85 字段结构化模式，9 个国家成本库与 48 个目标市场重定价版本
- 预计算 embeddings 与 Qdrant 预建向量快照（11 语言集合），支持语义搜索
- 4 个 n8n 工作流：文本/照片/PDF/CAD-BIM 输入生成估算
- 免费 REST 检索 API 与 Python/JavaScript/Rust/R/Shell 示例

## 适用场景

- 用 Telegram 机器人从工地照片或文字描述生成造价估算
- 从 Revit/IFC/DWG 模型导出做 4D/5D 造价分解
- 在 AI 编码助手中用自然语言查询工项单价与材料成本
- 为造价应用接入现成的多国价格数据库

## 场景标签

`工作流自动化` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L157: |`CIS-Russia-GESN-FER-TER/`|CIS base, 30 language and market editions, 55,719 work items|GESN / FER / TER|
> L240: DDC CWICR is not just a database - it's **ready-to-use fuel for AI-powered applications**. Whether you're building

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionEstimate-DDC-CWICR 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 290 --> 322
    line [292, 294, 295, 297, 300, 305, 306, 307, 309, 310, 311, 312, 314, 316, 317, 318, 320, 320]
```

2026-11-30 292 → 2026-12-29 320（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c9e4d7ae8324` · [字段定义](../../DATASET.md)*
