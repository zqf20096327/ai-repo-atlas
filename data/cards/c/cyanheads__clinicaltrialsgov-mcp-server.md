# cyanheads/clinicaltrialsgov-mcp-server

⭐ 104 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) · [官网](https://www.npmjs.com/package/clinicaltrialsgov-mcp-server) · 个人维护

**给 AI 客户端接入 ClinicalTrials.gov 检索与患者匹配的 MCP 服务器**

实现 MCP 协议的服务器，封装 ClinicalTrials.gov 注册库（60 万+研究）的访问，向 LLM 客户端提供 7 个工具：全文与字段级检索、按 NCT ID 取研究记录与已发布结果、字段名/取值发现、研究计数，以及按人口学特征与地理位置匹配招募中试验的患者匹配工具。无需 API key，支持 STDIO 与 Streamable HTTP 传输，提供公共托管端点，随 npm 包与 Docker 镜像分发，附带一个入门 Skill 与试验格局分析 Prompt。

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

- 7 个 MCP 工具覆盖检索、记录获取、结果读取、字段发现与患者匹配
- 支持 STDIO 与 Streamable HTTP 传输，提供公共托管服务器地址
- 无需 API key 即可访问 ClinicalTrials.gov 数据
- 附带 clinicaltrialsgov-guide Skill 与 analyze_trial_landscape Prompt

## 适用场景

- 让 Claude Desktop/Codex 等客户端检索临床试验数据
- 按患者人口学与地理条件匹配招募中的试验
- 做临床试验格局的统计分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Search ClinicalTrials.gov trials, retrieve study details and results, and match patients to candidate trials via MC
> L3:  7 Tools • 1 Resource • 1 Prompt • 1 Skill
> L15: Search 600K+ studies on ClinicalTrials.gov, the US National Library of Medicine's trial registry. Fetch full study 

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/clinicaltrialsgov-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-27"]
    y-axis "stars" 101 --> 105
    line [103, 102, 103, 104, 104]
```

2026-11-28 103 → 2026-12-27 104（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a5a87b57f7fc` · [字段定义](../../DATASET.md)*
