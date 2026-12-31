# frameIQ/pygaeb

⭐ 29 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/frameIQ/pygaeb) · [官网](https://pygaeb.readthedocs.io/) · 个人维护

**给建筑行业用户解析/校验/转换 GAEB XML 工程量清单的 Python 库**

pyGAEB 是处理德国 GAEB DA XML（2.0–3.3）文件的 Python 库，覆盖招标、投标、订单、成本估算与工程量计算等交换阶段（X31、X50–X52、X80–X89、X93–X97），统一输出 Pydantic v2 领域模型，支持跨阶段校验、文档 diff、程序化构建与版本转换，并可导出 PDF/Excel/Word/HTML/Markdown/CSV/pandas。可选 LLM 分类层经 LiteLLM 接入 100+ 供应商，为清单条目做语义分类与结构化抽取，带缓存与自定义分类法；另提供 MCP server 供 agent 查询文档。核心解析/写入功能零 LLM 依赖。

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

- 解析/校验/写入 GAEB DA XML 2.0–3.3 全版本并自动检测
- 可选 LLM 条目分类与结构化抽取，经 LiteLLM 支持 100+ 供应商
- 导出 PDF/Excel/Word/HTML/Markdown/CSV 与 pandas DataFrame
- 内置 MCP server，向 ChatGPT/Gemini/Claude 等 agent 暴露文档查询工具

## 适用场景

- 解析建筑招标/投标 GAEB 文件并生成 PDF 或 Excel 报表
- 对两份工程量清单做结构化 diff 与金额影响分析
- 用 LLM 对清单条目做建材类型分类与规格抽取
- 在 agent 中通过 MCP 查询 GAEB 文档内容

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L14: pyGAEB parses, validates, classifies, and writes GAEB DA XML files (versions 2.0 through 3.3), producing a unified 
> L16: An optional LLM classification layer enriches each item with a semantic construction element type via LiteLLM (100+
> L39: # Core parser + writer + export (zero LLM dependencies)

## 星数曲线

```mermaid
xychart-beta
    title "frameIQ/pygaeb 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-20", "2026-12-28", "2026-12-31"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-12-02 26 → 2026-12-31 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `601a35112a05` · [字段定义](../../DATASET.md)*
