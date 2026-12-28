# antonbabenko/deliberation

⭐ 198 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/antonbabenko/deliberation) · [官网](https://usedeliberation.com/) · 个人维护

**为编码代理提供跨厂商多模型第二意见与共识仲裁的 MCP 服务器**

Deliberation 是一个 MCP 服务器与 Claude Code 插件：将用户的计划、diff 或设计发送给其他厂商的模型（GPT、Gemini、Grok、本地模型、OpenRouter 400+ 模型）独立评审，agent 先盲评再收集面板意见，收敛需达到法定人数且外部评审员全部通过；被驳回的问题保留书面理由，分歧留在报告中，最终决策留给人类。内置 8 个领域专家角色，提供本地仪表盘（运行时间线、历史、健康统计）与按模型价值的分析器（标记可剔除模型）。支持 Claude Code、Codex、Cursor、Kiro 等多宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 盲评机制：agent 在看到面板前先记录自己的结论，不能靠自己的票通过
- 跨厂商仲裁：GPT、Gemini、Grok、Amazon Bedrock、本地模型与 OpenRouter 400+ 模型
- 按模型价值分析：延迟、token、一致性判定，标记『一致多贡献少』的可剔除模型
- 本地仪表盘：运行时间线、分歧矩阵、PII 脱敏（默认仅元数据）

## 适用场景

- 提交代码 diff 前让多个厂商的模型独立审查 bug 与安全问题
- 组织多模型架构辩论并用分歧矩阵定位真实缺陷
- 评估接入的各模型实际贡献，剔除冗余供应商

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: Deliberation is an MCP server and Claude Code plugin. In `/consensus`, your agent records its own verdict before it
> L83: It is not tied to Claude Code. The same MCP server runs on any MCP host, and Codex, Cursor,
> L88: You can use any subset of the providers. Deliberation detects which are configured and routes

## 星数曲线

```mermaid
xychart-beta
    title "antonbabenko/deliberation 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 187 --> 199
    line [188, 189, 190, 191, 192, 193, 196, 197, 198, 198]
```

2026-11-29 188 → 2026-12-28 198（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `394bca3d4a0c` · [字段定义](../../DATASET.md)*
