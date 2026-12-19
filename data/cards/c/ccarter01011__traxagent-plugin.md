# ccarter01011/traxagent-plugin

⭐ 245 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**给用 AI 的团队提供支出审计与 agent 安全扫描**

包含两部分：一是 AI spend，通过 Claude Code 插件及只读 MCP 服务器（traxagent.io/mcp）汇总 Anthropic、OpenAI、Gemini API、Claude Code、Codex、Cursor 等渠道的 AI 支出，按团队/个人聚合，回答自然语言支出问题并给出按实施难度排序的成本削减建议；二是 Agent Security Scan，本地 CLI 扫描 Claude Code、Cursor、Windsurf、Gemini CLI 与 MCP 配置中的密钥泄露、过宽权限等风险，评分并输出 JSON/SARIF。MCP 服务器依赖 TraxAgent 付费计划，免费额度至每月 $100 支出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 MCP 服务器可接入 Claude、ChatGPT、Cursor、VS Code 及任意 MCP 客户端
- 本地离线扫描 23 条 agent 安全规则，输出 JSON/SARIF 与 CI 退出码
- 按团队/个人聚合多厂商 AI 支出并生成节省建议
- 支持免费上传 CSV 审计与样本数据 demo，无需注册

## 适用场景

- 回答'各团队上月 AI 花了多少、哪些开销可省'类问题
- CI 中扫描开发者机器上的 agent 配置是否存在密钥与权限风险
- 为工程师设置每日/每周/每月 AI 支出上限并提前预警
- 盘点无主或未审批的 API 密钥与 AI 工具

## 场景标签

`网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: # TraxAgent: AI spend and agent security for your AI tools
> L5: **Two open tools for teams that build with AI.** See who spent your AI budget and what to fix, and check your agents
> L164: **Find the risky access in your AI agents before someone else does.** Developers' Claude Code, Cursor, Windsurf, G


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `20886e6bcfed` · [字段定义](../../DATASET.md)*
