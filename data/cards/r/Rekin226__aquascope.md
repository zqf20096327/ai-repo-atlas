# Rekin226/aquascope

⭐ 34 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Rekin226/aquascope) · [官网](https://rekin226-aquascope-explorer.static.hf.space/) · 个人维护

**给水文学研究者的一站式河流数据分析与开放数据平台**

将 39 个全球水文数据源统一为单一 Python schema，提供浏览器端 Explorer（无需安装与 API key）、Python 包与 CLI，覆盖洪水频率分析、FAO-56 作物需水、GR4J 校准等方法，并对外发布 75,951 个站点的开放存档数据集。AI 为可选层：无 key 时模板与工具链生成全部数字，有 key 时模型只挑选事实与动作或撰写报告文本，带花费上限，可配置 Anthropic/Groq 等提供方。支持导出 HEC-HMS/RAS/SSP、SWMM、MODFLOW 6 等模型输入格式，并提供 MCP 工具接入 Claude 等 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个全球水文数据源统一 Python API，发布 75,951 站点开放存档
- AI 引擎对数据集打分 27 种方法学并自动执行 26 条分析管线
- Study 工作流从问题到 Word/Excel/notebook 导出包，无 key 也可运行
- 提供 MCP 工具（find_stations、get_timeseries、analyze_station、flood_frequency）

## 适用场景

- 查找水文站并下载 CSV 或 HEC-RAS/SWMM 等模型输入
- 复现他人研究或在新站点运行洪水频率分析
- 生成带方法与图的 Word 报告用于工程或论文
- 在 QGIS 中通过插件检索站点目录

## 场景标签

`数据分析` `工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L36: AquaScope unifies **39 global water-data sources** behind one Python schema, then layers a full scientific computin
> L95: logged and can be undone, and all of it works without a key. With Chrome's built-in model or
> L116: bundle: Word, Excel, figures, notebook, findings and study YAML. Core studies run without

## 星数曲线

```mermaid
xychart-beta
    title "Rekin226/aquascope 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 35
    line [31, 34, 34]
```

2026-12-04 31 → 2027-01-02 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `92089e58291d` · [字段定义](../../DATASET.md)*
