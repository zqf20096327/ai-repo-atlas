# ccarter01011/traxagent-plugin

⭐ 244 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**让团队在 AI 工具内查询 AI 开销并扫描 agent 安全配置的 MCP 服务与插件**

本仓库提供两个工具：一是 AI spend，通过只读 MCP 服务器（https://www.traxagent.io/mcp）把 Anthropic、OpenAI、Gemini API 及 Claude Code、Codex、Cursor 等渠道的花费汇总到一处，按团队/个人分组，由 AI 给出按工作量排序的省费建议，并提供 demo 数据免登录试用；二是 Agent Security Scan，本机离线运行 43 项检查，扫描 Claude Code、Cursor、Windsurf、Gemini CLI、MCP 等配置中的风险访问，输出百分制评分与 SARIF/JSON。MCP 服务器属付费计划，免费额度至每月 $100 AI 花费。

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

- 只读 MCP 服务器可在 Claude、ChatGPT、Cursor、VS Code 及任意 MCP 客户端中使用
- spend-audit 读取 Claude Code 本地日志，按模型/项目/天/会话统计 API 价成本与缓存命中率
- Agent Security Scan 本机离线运行，43 项检查，输出评分、等级与 SARIF/JSON 供 CI 使用
- 提供免登录的 demo 数据与上传 CSV 的免费审计入口

## 适用场景

- 按团队和个人统计各 AI 渠道的月度开销并生成省费清单
- 上线前扫描开发机上 agent 配置中的泄露密钥与过宽权限
- 对比不同模型在同任务上的成功率与单次成功成本
- 为工程师设置日/周/月的 AI 花费上限并提前告警

## 场景标签

`网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **Two open tools for teams that build with AI.** See who spent your AI budget and what to fix, and check your agents
> L27: Your teams may pay for AI in 5 places or more: the Anthropic, OpenAI and Gemini APIs, Claude Code or Codex, Cursor,
> L166: *A free security audit of your AI agents: 43 checks, ranked fixes, live blocking with `traxagent guard`. Runs on y
> L182: **Find the risky access in your AI agents before someone else does.** Developers' Claude Code, Cursor, Windsurf, G

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-plugin 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27"]
    y-axis "stars" 243 --> 247
    line [246, 245, 244, 244]
```

2026-12-19 246 → 2026-12-27 244（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7c6825ddfe3e` · [字段定义](../../DATASET.md)*
