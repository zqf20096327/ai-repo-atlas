# tonone-ai/tonone

⭐ 84 · Go Template · MIT · 推送 2026-11-30 · [GitHub](https://github.com/tonone-ai/tonone) · [官网](https://second.tonone.ai) · 组织维护

**给 Claude Code 装 140 个专家 agent，按 S/M/L 范围规划工作**

安装到 Claude Code 的开源 agent 团队插件：140 个专家 agent 分属 15 个团队（工程、产品、营销、财务、法律等），外加 573 个 SKILL.md 工作流文档。用户向 lead agent（Apex/Helm）描述任务，系统按 S/M/L/XL 深度分层给出方案，列出参与的专家、token 预算与成本后再执行。每个专家支持 Build/Review/Recon 三种模式。提供精简版 tonone-core（15 agent/85 skills）、MCP 服务器 tonone-mcp 与 skills CLI 安装方式。需 Claude Code v1.0+。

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

- 140 个专家 agent 覆盖 15 个职能团队（工程/产品/收入/营销/财务等）
- lead agent 先给出 S/M/L 深度分层方案、token 预算与成本再执行
- 573 个 SKILL.md 格式技能，可通过 npx skills 单独安装到其他 agent
- tonone-mcp 只读 MCP 服务器推荐适配任务的 agent 与技能

## 适用场景

- solo founder 借助专家 agent 团队完成从工程到法务的多职能工作
- 接手陌生代码库时用 /apex-takeover 做并行侦察
- 按项目需求用 /apex-profile 裁剪 agent 名单以控制上下文开销

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 140 specialist agents in 15 teams for Claude Code, plus 573 skills. Tell the lead what you're building. It scopes th
> L26: Tonone is an open-source AI team you install into Claude Code. Not a generalist assistant — specialists. Each agent

## 星数曲线

```mermaid
xychart-beta
    title "tonone-ai/tonone 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-23", "2026-11-28", "2026-12-02"]
    y-axis "stars" 75 --> 85
    line [76, 77, 76, 77, 82, 83, 84, 84]
```

2026-10-30 76 → 2026-12-02 84（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a8af0b7fb60a` · [字段定义](../../DATASET.md)*
