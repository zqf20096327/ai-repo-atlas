# dbcls/togomcp

⭐ 24 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/dbcls/togomcp) · [官网](http://togomcp.rdfportal.org/) · 组织维护

**让 AI 助手经 SPARQL 查询生命科学 RDF 数据库的 MCP server**

一个 Model Context Protocol 服务器，向 Claude 等 AI 助手暴露 RDF Portal 及 GlyCosmos、TogoVar、WikiPathways 等数据库的 SPARQL 端点，以及 NCBI E-utilities、UniProt、ChEMBL、PDB 等选定 REST API 工具，覆盖蛋白质、基因组、化学、通路、疾病、文献等 13 类资源。提供托管远程服务器（免安装）与本地部署两条路径；KEGG 工具默认关闭，仅限学术机构用户在本地 stdio 模式下显式开启，且限速 3 请求/秒。支持 Docker 部署、可选的工具调用 JSONL 日志，以及面向论文的查询溯源工作流（ledger.yaml 可复现）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程托管服务器可直接使用，无需本地安装
- 以 SPARQL/REST 工具形式暴露 13 类生命科学数据库
- KEGG 工具双门控：本地 stdio + TOGOMCP_ENABLE_KEGG=1，且限速 3 请求/秒
- 面向论文的查询溯源：记录 tool call 到 ledger.yaml 并可复现

## 适用场景

- 用自然语言让 AI 助手查询 UniProt、ChEMBL、Reactome 等数据库
- 为论文记录并复现调查中使用的每条查询
- 自托管 MCP 端点并经反向代理对外提供查询服务

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L6: An MCP (Model Context Protocol) server that gives AI assistants (Claude, etc.) access to biological and biomedical R
> L16: - Python >= 3.11

## 星数曲线

```mermaid
xychart-beta
    title "dbcls/togomcp 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-03", "2026-12-12", "2026-12-20"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-21 21 → 2026-12-20 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ba30f8581f9c` · [字段定义](../../DATASET.md)*
