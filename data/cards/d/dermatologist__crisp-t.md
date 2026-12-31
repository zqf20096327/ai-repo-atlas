# dermatologist/crisp-t

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/dermatologist/crisp-t) · [官网](https://nuchange.ca/2025/10/crisp-t-ai-assisted-qualitative-research.html) · 个人维护

**面向研究者的文本+数值混合数据分析工具包**

CRISP-T 是一个定性研究工具包，将访谈记录、田野笔记等文本数据与问卷、人口统计等数值数据整合为统一语料库，提供归纳分析、文本主题与数值趋势的三角互证、语义搜索与可视化。通过 CLI 提供三个工具（crisp 分析、crispviz 可视化、crispt 语料管理）及 Web UI，并内置 MCP 服务器与 AI agent Skills，供 Claude Desktop 等平台调用做代理式分析。安装方式为 pip，机器学习与 XGBoost 功能为可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本+数值混合数据的统一语料库与三角互证分析
- 提供 MCP 服务器与 crisp-cli Skills 接入 AI agent 平台
- 三个 CLI 工具覆盖分析、可视化与语料查询
- 可选 Web UI，基于 GitHub Copilot SDK

## 适用场景

- 对访谈记录做编码词典与主题分析
- 将文本主题与问卷数值趋势做三角互证
- 文献综述中按语义筛选期刊文章
- 在 Claude Desktop 中通过 MCP 对数据做代理式分析

## 场景标签

`数据分析` `科研工具` `语义搜索` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L12: > ✨ **TL;DR** CRISP-T is a method and a toolkit for mixed-data (text + numeric) vibe analytics.
> L126: CRISP-T includes a **Model Context Protocol (MCP)** server, allowing AI agents (like Claude Desktop) to interact d
> L62: pip install crisp-t

## 星数曲线

```mermaid
xychart-beta
    title "dermatologist/crisp-t 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ac0d95d3374f` · [字段定义](../../DATASET.md)*
