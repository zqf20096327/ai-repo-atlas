# tonone-ai/tonone

⭐ 87 · Go Template · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tonone-ai/tonone) · [官网](https://second.tonone.ai) · 组织维护

**面向 Claude Code 等 CLI 的 140 个专业 agent 插件包**

Tonone 是可安装到 Claude Code 的开源 agent 团队插件：140 个按 15 个团队组织的专业 agent（工程、产品、收入、市场、财务、法务、设计、数据科学、安全运营等）与 576 个技能。用户向工程 lead（Apex）描述需求，它先给出 S/M/L/XL 深度分层方案，列出各层参与的 specialist、token 预算与成本，再执行所选层。另提供精简版 tonone-core（15 agent、85 技能，约 5,600 token 上下文）。兼容 GitHub Copilot CLI、Grok Build、Codex、Cursor、Antigravity、Capy 等宿主，并提供只读 MCP 服务器用于查询 agent 与技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 140 个专业 agent 分属 15 个团队，576 个技能
- Apex lead 按深度分层（S/M/L/XL）给出方案、token 预算与成本后再执行
- 每个 agent 提供 Build/Review/Recon 三种模式
- 多宿主支持：Claude Code、Copilot CLI、Grok Build、Codex、Cursor、Antigravity、Capy，另有只读 MCP 服务器

## 适用场景

- 单人创始人用 agent 团队覆盖工程到法务的各环节
- 接管已有代码库时并行侦察（/apex-takeover）
- 为不同项目裁剪 roster 控制上下文 token 成本
- 通过 MCP 客户端查询 140 个 agent 中哪个适合当前任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 140 specialist agents in 15 teams, plus 576 skills, for Claude Code, GitHub Copilot CLI, Grok Build, Codex, Cursor, 
> L26: Tonone is an open-source AI team you install into Claude Code. Not a generalist assistant — specialists. Each agent
> L122: `tonone-mcp` lets any MCP client ask which of the 140 agents and 576 skills fits a task. Read-only, no credentials

## 星数曲线

```mermaid
xychart-beta
    title "tonone-ai/tonone 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-14"]
    y-axis "stars" 76 --> 88
    line [77, 82, 83, 84, 85, 86, 87, 87]
```

2026-11-15 77 → 2026-12-14 87（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `0bd6bf65b382` · [字段定义](../../DATASET.md)*
