# huizhi-ai/agent-usage

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huizhi-ai/agent-usage) · 组织维护 · 中文 README

**给 AI 编码 agent 用户做本地 token 用量与成本诊断看板**

纯 Python 标准库（>=3.9、零第三方依赖、100% 本地运行）的 AI 编码 agent 用量监控工具，提供 Web 看板、CLI 与 stdio/HTTP MCP Server 三种形态。自动扫描本机 11 个 agent 数据源（Claude Code、Codex CLI、Cursor、Aider 等）的 JSONL/SQLite 日志，经 SQLite 增量索引统计 token 用量、缓存命中率、5 小时滚动配额节奏、订阅套餐 ROI 与长上下文膨胀诊断，并支持导出 SVG 分享卡片；数据保留在 127.0.0.1，本地端点带 Host/Origin 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖、本地优先：纯 Python 标准库，无需 pip/Docker/云数据库
- 自动检测 11 个本地编码 agent 数据源并去重
- 内置 stdio 与 Streamable HTTP MCP Server（6 工具 + 3 Prompts + 3 资源）
- 5 小时滚动 P90 配额节奏、订阅 ROI 与上下文膨胀诊断

## 适用场景

- 汇总查看多个 AI 编码 agent 的本月 token 花费与最贵会话
- 监控订阅套餐相对 API 计费的回本情况与 5 小时配额节奏
- 诊断长会话上下文膨胀导致的重复开销
- 通过 MCP 让 agent 自行查询和审计用量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Zero-dependency, local-first web dashboard, CLI, and MCP server to monitor token usage, cache efficiency, 5-hour q
> L25: - **AI-Native by Design**: Ships with a zero-dependency **stdio MCP server** (`agent-usage --mcp`), ready-to-paste 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c3835b1a7c5c` · [字段定义](../../DATASET.md)*
