# Rekin226/aquascope

⭐ 31 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Rekin226/aquascope) · [官网](https://rekin226-aquascope-explorer.static.hf.space/) · 个人维护 · 中文 README

**浏览器内水文数据探索与可复现分析平台**

AquaScope 将 39 个全球水数据源统一到一个 Python schema 之下，提供浏览器版 Explorer（免安装、核心功能无需 API key）、Python 库、CLI 与 Studio 报告工作流。覆盖洪水频率分析、FAO-56 作物需水等 26 条分析管线；AI 引擎可对 27 种研究方法按数据集评分并自动执行管线，'Ask the map' 支持自然语言操作地图。还发布含 75,951 个站点目录的开放数据档案；提供 MCP 服务器接入 Claude 等 MCP 客户端。带 API key 时模型撰写报告文本，数字来自工具计算。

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

- 统一 39 个全球水数据源的 Python API
- 浏览器 Explorer 免安装运行，核心流程无需 API key
- 26 条分析管线与 5,200+ 项回归测试（含 CAMELS 基准）
- 提供 MCP 服务器（find_stations/get_timeseries/analyze_station/flood_frequency）

## 适用场景

- 查找水文站并检查其可用记录后导出 CSV 或 HEC-HMS/RAS 等模型输入
- 在浏览器中复现他人已记录的河流分析研究
- 用自然语言让地图切换图层、移动视角、选定日期
- 在本机运行研究流程生成 Word/Excel/notebook 报告包

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L36: AquaScope unifies **39 global water-data sources** behind one Python schema, then layers a full scientific computin
> L116: bundle: Word, Excel, figures, notebook, findings and study YAML. Core studies run without
> L154: It needs no key: the playbooks plan and the templates write. If you have one, the Studio asks: paste it

## 星数曲线

```mermaid
xychart-beta
    title "Rekin226/aquascope 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-22 31 → 2026-12-21 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `58c76906ab6f` · [字段定义](../../DATASET.md)*
