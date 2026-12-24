# ccarter01011/traxagent-plugin

⭐ 244 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**为使用 AI 工具的团队做 AI 支出审计与 agent 安全扫描**

面向使用 Claude、ChatGPT、Cursor 等 AI 工具的团队：一是 AI spend 工具，按团队和个人汇总 Anthropic/OpenAI/Gemini API、Claude Code、Codex、Cursor 等多个来源的支出，给出按投入排序的省钱建议与预算上限预警；二是 Agent Security Scan，在本地离线检查 Claude Code、Cursor、Gemini CLI、MCP 等配置中的密钥泄露、shell 权限等风险，输出 100 分制评分与 SARIF/JSON 供 CI 使用。以只读 MCP server 形式接入 Claude Code 插件、Cursor、Gemini CLI、Codex 等客户端，MCP server 托管在付费计划上，Scan 提供 pip 与 curl 快速运行方式。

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

- 按团队/个人汇总多厂商 AI 支出并给出排序的成本修复建议
- 本地离线运行的 agent 安全扫描：38 项检查、100 分制评分、SARIF/JSON 输出
- 只读 MCP server，支持 Claude、ChatGPT、Cursor、VS Code、Gemini CLI、Codex 等
- 支持支出上限（spend cap）预测与超额预警

## 适用场景

- 搞清楚各团队上月 AI 花了多少钱、该先做哪些成本优化
- 检查开发者的 agent/MCP 配置是否有密钥泄露或过度权限
- 在 CI 中以 SARIF 结果持续检查 agent 安全暴露面
- 给工程师设置按日/周的 AI 支出上限并提前预警

## 场景标签

`网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L27: Your teams may pay for AI in 5 places or more: the Anthropic, OpenAI and Gemini APIs, Claude Code or Codex, Cursor,
> L166: *A free security audit of your AI agents: 38 checks, ranked fixes, live blocking with `traxagent guard`. Runs on y
> L182: **Find the risky access in your AI agents before someone else does.** Developers' Claude Code, Cursor, Windsurf, G

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-plugin 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 243 --> 247
    line [246, 245, 244, 244]
```

2026-12-19 246 → 2026-12-24 244（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `898aac9fb727` · [字段定义](../../DATASET.md)*
