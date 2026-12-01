# SemiAnalysisAI/InferenceX-app

⭐ 50 · TypeScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/SemiAnalysisAI/InferenceX-app) · [官网](https://inferencex.com) · 组织维护 · 中文 README

**为 InferenceX 基准数据提供可视化的 Next.js 仪表板**

InferenceX™ 的配套仪表板，用于可视化 LLM 推理基准数据。InferenceX 每晚在主流硬件平台上以最新软件对热门模型跑基准，扫描不同张量并行规模与最大并发请求数，生成吞吐-延迟曲线。本仓库是数据展示端：Next.js 前端经 API 路由读取 Neon PostgreSQL 只读副本，D3.js 绘制交互图表；另含 MCP 服务器，通过只读基准工具暴露同一数据库。需 Node.js 24.x、Bun 与可用 PostgreSQL 数据库，部署于 Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- D3.js 交互图表展示吞吐 vs. 延迟基准数据
- 支持标准 PostgreSQL 与 Neon 两种数据库后端
- 内置 MCP 服务器，以只读工具暴露基准数据
- monorepo 含前端、共享常量、DB/ETL 与 MCP 四个包

## 适用场景

- 查看 InferenceX 每晚基准产生的模型-硬件性能数据
- 对比不同张量并行与并发配置下的吞吐-延迟表现
- 通过 MCP 工具以只读方式查询基准数据库

## 场景标签

`模型评测` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A Next.js dashboard for visualizing ML inference benchmark data. DB-backed with Neon PostgreSQL, React Query for dat
> L11: LLM inference performance is a major concern of providing AI services, but accurate performance analysis remains el
> L20: The MCP server exposes read-only benchmark tools through the same `db` and `constants` packages, without depending 

## 星数曲线

```mermaid
xychart-beta
    title "SemiAnalysisAI/InferenceX-app 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-18", "2026-12-01"]
    y-axis "stars" 46 --> 52
    line [49, 50, 47, 51, 50, 50]
```

2026-10-29 49 → 2026-12-01 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `af1ae08a3670` · [字段定义](../../DATASET.md)*
