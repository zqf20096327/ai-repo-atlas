# Rekin226/aquascope

⭐ 34 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Rekin226/aquascope) · [官网](https://rekin226-aquascope-explorer.static.hf.space/) · 个人维护 · 中文 README

**面向水文研究者与工程师的浏览器端河流数据探索与分析平台**

AquaScope 将 39 个全球水资源数据源统一到一个 Python schema 下，提供河流站点检索、观测记录检查与 CSV/HEC-HMS/MODFLOW 等多格式导出；内置洪水频率、FAO-56 作物需水等科学计算方法，AI 引擎对数据集匹配 27 种研究方法并自动执行 26 条分析管线。核心 Explorer 工作流无需安装与 API key，浏览器内运行（Pyodide）；另提供 pip 安装的 CLI、Studio 报告工作流与 MCP 服务器。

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

- 39 个全球水资源数据源的统一 Python API
- AI 引擎对数据集评分 27 种方法学并自动执行 26 条分析管线
- 浏览器端 Explorer（Pyodide），核心工作流无需 API key
- MCP 服务器暴露 find_stations/get_timeseries/analyze_station/flood_frequency 工具

## 适用场景

- 检索全球水文站并导出可复现的数据与图表
- 在浏览器中运行洪水频率与作物需水分析
- 通过自然语言操控地图视图与图层
- 生成交付级水文研究报告（Word/Excel/notebook）

## 场景标签

 · 领域:水文/环境科学

## 证据(README 行号)

> L8: No installation; core Explorer workflows need no API key.
> L36: AquaScope unifies **39 global water-data sources** behind one Python schema, then layers a full scientific computin
> L131: Prefer an assistant? `pip install "aquascope[mcp]"` then `claude mcp add aquascope -- aquascope mcp` gives Claude 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `eec27516ff86` · [字段定义](../../DATASET.md)*
