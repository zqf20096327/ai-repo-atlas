# cyanheads/clinicaltrialsgov-mcp-server

⭐ 105 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) · [官网](https://www.npmjs.com/package/clinicaltrialsgov-mcp-server) · 个人维护

**给 MCP 客户端检索与匹配 ClinicalTrials.gov 临床试验的工具服务器**

一个 MCP 服务器，提供 8 个工具、1 个资源、1 个提示与 1 个技能：检索 ClinicalTrials.gov 注册库中 60 万+ 项研究，读取研究全记录、已发布结果及上传的方案/统计分析计划/知情同意书文本，发现字段与合法取值，并按人口学与条件将患者匹配到招募中试验。支持 STDIO 与 Streamable HTTP 两种传输，无需 API key，提供公共托管实例，可通过 Claude Desktop、Codex、GitHub Copilot 一键安装，npm 包与 Docker 镜像分发。文档读取不含 OCR，扫描页不可解析。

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

- 8 个 MCP 工具覆盖搜索、记录/结果/文档读取、字段发现、计数分组与患者匹配
- 读取上传的 PDF 方案、统计分析计划与知情同意书文本（不支持 OCR）
- STDIO 与 Streamable HTTP 双传输，提供公共托管服务器且无需 API key
- 附带 clinicaltrialsgov-guide 技能，补充查询语法与状态词汇

## 适用场景

- 在支持 MCP 的 AI 客户端中检索临床试验并按状态/分期/地理位置过滤
- 将患者画像匹配到招募中的候选试验
- 分析临床试验格局，按赞助方、国家、年份等分组统计
- 查阅某项研究的方案文本或已发布结果

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Search ClinicalTrials.gov trials, retrieve study details, results, and protocol text, and match patients to candida
> L3:  8 Tools • 1 Resource • 1 Prompt • 1 Skill
> L11: **Public Hosted Server:** https://clinicaltrials.caseyjhand.com/mcp

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/clinicaltrialsgov-mcp-server 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 101 --> 106
    line [103, 102, 103, 104, 105, 105]
```

2026-12-03 103 → 2027-01-02 105（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b543e4868b52` · [字段定义](../../DATASET.md)*
