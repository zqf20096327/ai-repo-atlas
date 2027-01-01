# damionrashford/RivalSearchMCP

⭐ 145 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/damionrashford/RivalSearchMCP) · 个人维护

**面向 AI agent 的确定性研究 MCP 服务器：聚合多源检索**

基于 FastMCP 的 MCP 服务器，提供 9 个工具：多引擎网页搜索、多平台社交检索、学术与数据集搜索、新闻聚合、GitHub 仓库检索、文档抽取（含进程内 OCR）、站点遍历、来源评分与跨源冲突检测。服务器内部不运行 LLM，输出确定性结构化结果供调用方模型综合；所有工具两分钟内返回，支持部分结果。无需 API key，可作为远程服务器或本地 uv 安装运行，提供 Claude Code 与 OpenAI Codex 插件及独立 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个检索/分析工具，覆盖网页、社交、新闻、学术、GitHub、文档
- 无服务器内 LLM，输出确定性结构化结果并带质量评分与冲突检测
- 无需 API key，作为远程 MCP 服务器或本地 uv 安装运行
- 提供 Claude Code / OpenAI Codex 插件与独立 Agent Skill、CLI 客户端

## 适用场景

- 让 AI 助手跨网页、社交、学术多源做主题研究并标记冲突
- 为竞品或公司调研聚合新闻、GitHub 活动与讨论
- 从 PDF/Word/图片中抽取文本供 agent 后续处理
- 为论文与数据集检索 OpenAlex、arXiv、PubMed 等来源

## 场景标签

`OCR` `网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L15: **Deterministic research MCP server — web + social + academic + news + code + docs, all in one place. No API keys, 
> L31: **No LLM runs inside the server.** Every tool returns deterministic, auditable output — the caller's model does the
> L49: RivalSearchMCP runs as a **remote MCP server** hosted on FastMCP. Just follow the steps below to install, and go.

## 星数曲线

```mermaid
xychart-beta
    title "damionrashford/RivalSearchMCP 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 140 --> 146
    line [142, 141, 142, 143, 144, 145, 145]
```

2026-12-02 142 → 2027-01-01 145（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4781cc8618c9` · [字段定义](../../DATASET.md)*
