# tonone-ai/tonone

⭐ 85 · Go Template · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tonone-ai/tonone) · [官网](https://second.tonone.ai) · 组织维护

**为 Claude Code 提供的 140 个专业 Agent 团队插件，先给方案与成本再执行**

一个安装到 Claude Code 等编程助手的开源插件，包含 15 个团队共 140 个专业 Agent 与 574 个技能，覆盖工程、产品、收入、市场、财务、法务、设计、数据科学等领域。工程负责人 Apex 接收需求后按 S/M/L/XL 深度分层给出方案，列出各层使用的专家、token 预算与成本，用户选择后执行。可用 /apex-profile 裁剪名单以降低上下文占用；另提供 tonone-core 精简版（15 Agent + 85 技能）与只读 MCP 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 140 个专业 Agent 分 15 个团队，574 个技能
- S/M/L/XL 分层方案，执行前显示涉及的专家、token 预算与成本
- tonone-core 精简版约 5,600 token 上下文，可用 /apex-profile 裁剪至 ~3,300 token
- 同一插件支持 Copilot CLI、Grok Build、Codex、Cursor、Antigravity 等宿主

## 适用场景

- 独立创始人用 Agent 团队完成从工程到法务的多领域工作
- 继承陌生代码库时用 /apex-takeover 并行侦察系统
- 让 Agent 先报成本与范围，再选定深度层级执行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 140 specialist agents in 15 teams, plus 574 skills, for Claude Code, GitHub Copilot CLI, Grok Build, Codex, Cursor a
> L26: Tonone is an open-source AI team you install into Claude Code. Not a generalist assistant — specialists. Each agent
> L32: **Prerequisites:** Claude Code v1.0+

## 星数曲线

```mermaid
xychart-beta
    title "tonone-ai/tonone 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 75 --> 86
    line [77, 76, 77, 82, 83, 84, 85, 85]
```

2026-11-02 77 → 2026-12-05 85（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `eb12cfa7088d` · [字段定义](../../DATASET.md)*
