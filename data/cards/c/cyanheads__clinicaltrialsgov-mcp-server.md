# cyanheads/clinicaltrialsgov-mcp-server

⭐ 102 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) · [官网](https://www.npmjs.com/package/clinicaltrialsgov-mcp-server) · 个人维护

**供 MCP 客户端检索 ClinicalTrials.gov 并做患者入组匹配的服务器**

封装 ClinicalTrials.gov（美国国家医学图书馆试验注册库，60 万+ 研究）的 MCP 服务器，提供 7 个工具：全文与字段级检索、按 NCT ID 读取完整方案记录、查询计数、字段值/字段定义发现、读取已发布结果（结局、不良事件、参与者流向、基线），以及按年龄/性别/条件/地理位置匹配正在招募的试验。无需 API key，支持 STDIO 与 Streamable HTTP 两种传输，提供 npm 包与 Docker 镜像，并附公共托管端点。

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

- 7 个 MCP 工具覆盖检索、记录读取、结果获取与患者匹配
- 无需 API key，支持 STDIO 与 Streamable HTTP 传输
- 提供 1 个资源、1 个 prompt 与 1 个查询语法 skill
- 提供公共托管服务器端点

## 适用场景

- 让支持 MCP 的客户端直接检索临床试验数据
- 按患者人口学与条件信息筛选候选招募试验
- 开展临床试验领域的数据驱动分析（含引导 prompt）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Search ClinicalTrials.gov trials, retrieve study details and results, and match patients to candidate trials via MC
> L3:  7 Tools • 1 Resource • 1 Prompt • 1 Skill
> L15: Search 600K+ studies on ClinicalTrials.gov, the US National Library of Medicine's trial registry. Fetch full study 

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/clinicaltrialsgov-mcp-server 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-22", "2026-11-28", "2026-12-04", "2026-12-05"]
    y-axis "stars" 97 --> 104
    line [99, 98, 100, 101, 102, 103, 102, 102]
```

2026-11-02 99 → 2026-12-05 102（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `68bf52353bb9` · [字段定义](../../DATASET.md)*
