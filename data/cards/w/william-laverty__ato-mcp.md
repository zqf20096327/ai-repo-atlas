# william-laverty/ato-mcp

⭐ 22 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/william-laverty/ato-mcp) · [官网](https://ato-mcp.com.au) · 个人维护

**为 AI agent 接入 34,500+ 澳大利亚税务文件并给出带引文答案的 MCP 服务器**

以 MCP 服务器形式将 ATO 指南、立法与公开裁定（34,500+ 文档、286,000+ 可检索段落，每月更新）接入用户的 AI 客户端。提供 4 个工作流工具（扣除项发现、折旧表、BAS 清单、审计风险标记）与 8 个检索类工具（search、get_doc、get_definition、get_threshold 等），输出结构化数据与可解析的 ATO 引文。通过 npx/npm 本地 stdio 或托管远程端点（OAuth 登录）接入 Claude Code、Codex CLI、Gemini CLI、VS Code、Cursor 等。声明为信息基础设施而非税务建议，托管平台与语料为专有，提供商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 34,500+ ATO 文档，含立法点时感知与 64,000+ 交叉引用
- 12 个工具：扣除发现、折旧、BAS 清单、审计风险检查加 8 个检索工具
- 支持本地 stdio 与远程托管端点（OAuth 浏览器登录）两种接入方式
- 所有工作流输出结构化数据与可解析的 ATO 引文

## 适用场景

- 让 AI 客户端回答需引用 ATO 指南与立法条文的税务问题
- 个人或小企业主让 agent 从银行流水梳理可申报扣除项
- 在报税前用 agent 检查草稿申报的审计风险模式
- 查询随时间变化的税务阈值（如 GST 注册门槛、instant asset write-off）

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: Australian Tax MCP. Your AI agent, fluent in Australian tax. The MCP server for Australian tax law.
> L5: **Connect your AI agent to 34,500+ ATO documents (guidance, legislation, and
> L144: ## The 12 tools
> L163: **Retrieval:** `search` (ranked, cited passages), `get_chunks`,

## 星数曲线

```mermaid
xychart-beta
    title "william-laverty/ato-mcp 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-21"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-22 19 → 2026-12-21 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `97dd2c05ca77` · [字段定义](../../DATASET.md)*
