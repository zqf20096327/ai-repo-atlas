# ccarter01011/traxagent-plugin

⭐ 244 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**为使用 AI 工具的团队聚合 AI 开支数据并扫描 agent 安全风险**

包含两个工具：AI spend 部分从 Anthropic、OpenAI、Gemini API 及 Claude Code、Codex、Cursor、席位订阅等多处拉取开支数据，按团队与个人聚合，由 AI 复核给出降本建议与月度金额；以 Claude Code 插件和只读 MCP 服务器形式提供，可在 Claude、ChatGPT、Cursor、VS Code、Gemini CLI 等客户端中使用，MCP 服务器属于付费计划，月度 $100 以内开支免费。Agent Security Scan 部分在本地离线运行 42 项检查，扫描各 coding agent 配置中的风险访问，输出评分、JSON/SARIF 供 CI 使用，并提供 traxagent guard 阻断。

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

- 每晚聚合多个 API 与工具的 AI 开支，按团队/个人分组并生成排序的降本清单
- 只读 MCP 服务器，支持 Claude Code、Cursor、Gemini CLI、Codex 等插件接入，OAuth 登录无 token 复制
- 本地离线运行 42 项 agent 安全检查，输出 0-100 评分与 A-F 等级，支持 JSON/SARIF 供 CI
- 支持按任务类型比较各模型成功率与单位成功成本

## 适用场景

- 向 Claude 提问上周各团队 AI 花费并获取降本建议
- 检查团队的 agent 配置是否存在密钥泄露或过度权限
- 为工程师设置 AI 开支上限并提前预警

## 场景标签

`网络安全` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Two open tools for teams that build with AI.** See who spent your AI budget and what to fix, and check your agents
> L166: *A free security audit of your AI agents: 42 checks, ranked fixes, live blocking with `traxagent guard`. Runs on y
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `4276086e4e5f` · [字段定义](../../DATASET.md)*
