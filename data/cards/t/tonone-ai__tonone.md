# tonone-ai/tonone

⭐ 86 · Go Template · MIT · 推送 2026-12-05 · [GitHub](https://github.com/tonone-ai/tonone) · [官网](https://second.tonone.ai) · 组织维护

**给 Claude Code 等编码工具装 140 个专家 agent 的插件包**

以 Claude Code 插件形式分发的多智能体集合：140 个专家 agent 分为 15 个团队（工程、产品、收入、营销、财务、法务等），并带 574 个技能。工程负责人 Apex 接收用户要构建的内容描述，先给出 S/M/L/XL 深度分层方案，列出每个层级涉及的专家、token 预算与成本，再由用户选定执行。每个专家有 Build/Review/Recon 三种模式，支持 /apex-profile 按项目裁剪 roster 以压缩上下文开销。也可单独安装 15 agent 的 tonone-core 精简版。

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

- 140 个专家 agent 分 15 团队，574 个技能
- Apex 负责人先给 S/M/L/XL 分层方案与成本，选定后执行
- 支持 GitHub Copilot CLI、Grok Build、Codex、Cursor、Antigravity、Capy 等宿主（部分标注未测试）
- 提供只读 MCP 服务器 tonone-mcp 查询 agent/技能匹配

## 适用场景

- 单人创始人在 Claude Code 里获得覆盖多职能的 agent 团队
- 接手陌生代码库时用 /apex-takeover 做并行侦察
- 按项目裁剪 roster 控制 token 开销

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 140 specialist agents in 15 teams, plus 574 skills, for Claude Code, GitHub Copilot CLI, Grok Build, Codex, Cursor, 
> L26: Tonone is an open-source AI team you install into Claude Code. Not a generalist assistant — specialists. Each agent
> L122: `tonone-mcp` lets any MCP client ask which of the 140 agents and 574 skills fits a task. Read-only, no credentials

## 星数曲线

```mermaid
xychart-beta
    title "tonone-ai/tonone 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-07"]
    y-axis "stars" 75 --> 87
    line [76, 77, 82, 83, 84, 85, 86]
```

2026-11-07 76 → 2026-12-07 86（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b7683ffac9d8` · [字段定义](../../DATASET.md)*
