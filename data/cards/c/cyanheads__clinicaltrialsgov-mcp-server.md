# cyanheads/clinicaltrialsgov-mcp-server

⭐ 104 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) · [官网](https://www.npmjs.com/package/clinicaltrialsgov-mcp-server) · 个人维护

**面向 MCP 客户端的 ClinicalTrials.gov 试验检索与患者匹配服务器**

以 MCP 协议（STDIO 或 Streamable HTTP）封装 ClinicalTrials.gov 注册库的访问层：提供 7 个工具覆盖全文与字段级检索、按 NCT ID 获取完整方案记录与已发布结果、字段元数据发现、查询计数，以及按人口学/条件/生物标志物匹配招募中试验的患者筛选工具；另含 1 个资源、1 个分析提示与 1 个使用指南技能。无需 API key，可通过 npm 包或 Docker 镜像部署，并有公共托管实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 MCP 工具：检索、记录获取、计数、字段发现、结果读取与患者匹配
- 字段级过滤/排序/分页/地理半径过滤，与 ClinicalTrials.gov REST 名称别名兼容
-  Typed errors 体系区分限流、上游超时等失败原因
- npm 包、Docker 镜像与公共托管实例多种部署方式

## 适用场景

- 让支持 MCP 的 AI 客户端检索和汇总临床试验数据
- 按患者画像筛选招募中的候选试验
- 对试验领域做数据驱动的格局分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Search ClinicalTrials.gov trials, retrieve study details and results, and match patients to candidate trials via MC
> L3:  7 Tools • 1 Resource • 1 Prompt • 1 Skill
> L15: Search 600K+ studies on ClinicalTrials.gov, the US National Library of Medicine's trial registry. Fetch full study 

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/clinicaltrialsgov-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-26"]
    y-axis "stars" 101 --> 105
    line [102, 103, 102, 103, 104, 104]
```

2026-11-27 102 → 2026-12-26 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `503ac4aff3d8` · [字段定义](../../DATASET.md)*
