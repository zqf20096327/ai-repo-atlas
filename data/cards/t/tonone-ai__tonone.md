# tonone-ai/tonone

⭐ 87 · Go Template · MIT · 推送 2026-12-17 · [GitHub](https://github.com/tonone-ai/tonone) · [官网](https://second.tonone.ai) · 组织维护

**为 Claude Code 等编码 CLI 提供 140 个专项 agent 与 576 个技能的插件**

Tonone 是可安装到 Claude Code 的开源 agent 团队插件：140 个专项 agent 分属 15 个团队（工程、产品、营收、营销、财务等），配 576 个技能。用户告诉工程 lead（Apex）要构建什么，它把工作拆成 S/M/L/XL 深度档位，列出各档位调用的专家、token 预算与成本后再执行。除 Claude Code 外，README 还给出 GitHub Copilot CLI、Grok Build、Codex、Cursor、Antigravity、Capy 的安装路径，部分未实测；提供精简版 tonone-core（15 agent、85 技能）与只读 MCP 服务器。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 140 个专项 agent 分属 15 个团队，覆盖工程、产品、法务、安全运维等域
- Apex lead 按深度档位（S/M/L/XL）给出 token 预算与成本后再执行
- 提供精简版 tonone-core（约 5,600 token 上下文）与 /apex-profile 按项目裁剪名册
- 同一插件格式兼容 GitHub Copilot CLI、Grok Build、Codex、Cursor、Capy、Antigravity

## 适用场景

- 独立开发者用一个插件获得多领域专家支持来构建 SaaS
- 接管继承的代码库时运行并行侦察（/apex-takeover）
- 在 Claude Code 之外的编码 CLI 中复用同一批技能与 agent 定义

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 140 specialist agents in 15 teams, plus 576 skills, for Claude Code, GitHub Copilot CLI, Grok Build, Codex, Cursor, 
> L26: Tonone is an open-source AI team you install into Claude Code. Not a generalist assistant — specialists. Each agent
> L83: All three read the same `SKILL.md` files and `AGENTS.md`, but each has its own agent format and plugin manifest. `s

## 星数曲线

```mermaid
xychart-beta
    title "tonone-ai/tonone 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-21"]
    y-axis "stars" 81 --> 88
    line [82, 83, 84, 85, 86, 87, 87]
```

2026-11-22 82 → 2026-12-21 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `72e503bb019c` · [字段定义](../../DATASET.md)*
