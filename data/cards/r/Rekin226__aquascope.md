# Rekin226/aquascope

⭐ 31 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Rekin226/aquascope) · [官网](https://rekin226-aquascope-explorer.static.hf.space/) · 个人维护 · 中文 README

**面向水文研究者：浏览器内统一 38 个全球水数据源并做可复现河流分析**

以 Python 库与浏览器应用形式提供：将 38 个全球水数据源统一到一个 Python schema，提供洪水频率计算、FAO-56 作物需水等 26 条分析流水线，并给出含 75,951 个站点目录的开放数据档案。核心 Explorer 工作流无需安装与 API key；可选接入 LLM 用于规划研究步骤、按自然语言操作地图与撰写报告文字，数值一律由代码计算而非模型生成，LLM 输出设有支出上限。提供 PyPI 安装、CLI、MCP 工具与浏览器内演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 38 个全球水数据源的单一 Python API
- 浏览器内运行，核心工作流无需安装与 API key
- AI 引擎对 27 种研究方法打分并自动执行 26 条分析流水线
- 导出兼容 HEC-HMS/HEC-RAS/SWMM/MODFLOW 6 及 R、QGIS、DuckDB、Julia

## 适用场景

- 查找河流测站并下载其可用记录与图表
- 复现已发布的水文研究计划到其他测站
- 在浏览器中做洪水淹没与汇流计算并导出 Word/Excel 报告
- 通过 MCP 客户端调用测站检索与时序分析工具

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L36: AquaScope unifies **38 global water-data sources** behind one Python schema, then layers a full scientific computin
> L8: No installation; core Explorer workflows need no API key.
> L95: logged and can be undone, and all of it works without a key. With Chrome's built-in model or

## 星数曲线

```mermaid
xychart-beta
    title "Rekin226/aquascope 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-11 31 → 2026-12-10 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d5bed5e4e710` · [字段定义](../../DATASET.md)*
