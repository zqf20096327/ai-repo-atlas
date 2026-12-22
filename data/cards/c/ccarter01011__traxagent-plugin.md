# ccarter01011/traxagent-plugin

⭐ 244 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**面向 AI 团队的支出审计与 agent 安全扫描工具**

包含两个开源工具：一是只读 MCP 服务器与 Claude Code 插件，聚合 Anthropic、OpenAI、Gemini API、Claude Code、Codex、Cursor 及席位订阅的 AI 支出，按团队/人统计并给出按优先级排序的省钱建议，可由 Claude 直接生成 PR 落地修复；二是本地运行的 Scan CLI，对 Claude Code、Cursor、Windsurf、Gemini CLI、MCP 等配置做 28-30 项安全检查，输出评分与 JSON/SARIF。MCP 服务器依赖 TraxAgent 账号与商业套餐，免费额度为每月 $100 支出。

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

- 只读 MCP 服务器，可在 Claude、ChatGPT、Cursor、VS Code 及任意 MCP 客户端接入
- 聚合 5 类渠道的 AI 支出并按团队/人每日汇总，输出按风险排序的省钱清单
- 本地离线运行的 Scan CLI，输出评分、分级与 JSON/SARIF 供 CI 使用
- traxagent guard 可实时拦截高风险 agent 操作

## 适用场景

- 向 Claude 用自然语言询问各团队上月 AI 支出与优先修复项
- 在 CI 中扫描开发者机器上的 agent 配置以发现泄露密钥等风险
- 为工程师设置 AI 支出上限并提前预警
- 比较不同模型在同类任务上的成功率与单位成功成本

## 场景标签

 · 领域:AI 治理/FinOps/安全

## 证据(README 行号)

> L5: **Two open tools for teams that build with AI.** See who spent your AI budget and what to fix, and check your agents
> L27: Your teams may pay for AI in 5 places or more: the Anthropic, OpenAI and Gemini APIs, Claude Code or Codex, Cursor,
> L166: **Find the risky access in your AI agents before someone else does.** Developers' Claude Code, Cursor, Windsurf, G

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-plugin 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 243 --> 247
    line [246, 245, 244, 244]
```

2026-12-19 246 → 2026-12-22 244（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7c03d500847b` · [字段定义](../../DATASET.md)*
