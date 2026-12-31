# Consensus-NLP/consensus-mcp

⭐ 32 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Consensus-NLP/consensus-mcp) · [官网](https://docs.consensus.app/consensus-mcp) · 组织维护

**给 Claude/ChatGPT 等 MCP 客户端接入 4 亿+论文语义检索的服务器**

Consensus 官方的远程 MCP 服务器，托管于 mcp.consensus.app，无需本地安装。为 Claude、ChatGPT、Cursor、VS Code、Windsurf 等 MCP 客户端提供对 4 亿+学术文章（含全部 PubMed）的语义检索，结果带 DOI、被引数、研究类型、样本量与一句话要点；提供 16 个工具，覆盖论文搜索、研究 Agent Thread、全文读取、引文/参考文献查询与文献收藏管理。按订阅计划限制每次返回论文数，支持 OAuth 与 API key 认证，宣称 SOC 2 Type II 且不用客户数据训练模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 400M+ 学术文章索引，含全部 PubMed，每周更新，支持 19 种研究类型过滤与 SJR 期刊质量过滤
- 16 个 MCP 工具：search、研究 Agent Thread、全文/引文/参考文献、文献库集合管理
- 托管远程服务器（Streamable HTTP），OAuth/API key/SSO 接入，无需自托管
- 附带的 research workflow skills：文献综述助手、NIH 基金查找、课程阅读清单等

## 适用场景

- 在 Claude 或 ChatGPT 里做文献综述，筛 RCT 与 meta 分析并生成带引用的总结
- 药物研发中为内部 AI scientist 检索靶点/机制的同行评审证据
- 让编程 agent（Claude Code/Cursor）获得文献搜索工具
- 核查草稿中的论断是否有真实论文支持

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L10: The official Consensus MCP server gives Claude, ChatGPT, Cursor, VS Code, Microsoft 365 Copilot, Perplexity and any
> L12: It's a hosted remote server, so there's nothing to install. Connect, ask a research question, and get back ranked p
> L130: The server has 16 tools. Your assistant picks the right one for the question.

## 星数曲线

```mermaid
xychart-beta
    title "Consensus-NLP/consensus-mcp 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 29 --> 33
    line [30, 31, 30, 31, 32, 32]
```

2026-12-02 30 → 2026-12-31 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6172aa1fb629` · [字段定义](../../DATASET.md)*
