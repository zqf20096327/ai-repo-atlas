# tonone-ai/tonone

⭐ 87 · Go Template · MIT · 推送 2026-12-17 · [GitHub](https://github.com/tonone-ai/tonone) · [官网](https://second.tonone.ai) · 组织维护

**面向 Claude Code 等编码 CLI 的 140 个专家 agent 插件包**

以 Claude Code 插件形式分发的 agent 与技能集合：140 个专家 agent 分为 15 个团队（工程、产品、营收、营销、法务等），附 576 个技能。用户向 lead（Apex）描述要构建的内容，它给出 S/M/L/XL 深度档位，列出各档使用的专家、token 预算与费用后再执行。提供精简版 tonone-core（15 agent、85 技能）以降低启动上下文占用，并为 Copilot CLI、Grok Build、Codex、Cursor、Capy、Antigravity 提供移植格式；部分平台的 agent 加载标注为未测试。MIT 许可。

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

- 140 个专家 agent 分 15 个团队，576 个技能
- lead 先输出 S/M/L 档位、涉及专家与成本再执行
- tonone-core 精简版约 5,600 tokens 启动上下文
- 只读 MCP 服务器 tonone-mcp 查询任务匹配的 agent/技能

## 适用场景

- 在 Claude Code 中按领域调用专家 agent 构建功能
- 用 /apex-profile 按项目裁剪 roster 降低 token 占用
- 接手既有代码库时运行并行侦察（/apex-takeover）

## 场景标签

`编码 Agent` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: 140 specialist agents in 15 teams, plus 576 skills, for Claude Code, GitHub Copilot CLI, Grok Build, Codex, Cursor, 
> L26: Tonone is an open-source AI team you install into Claude Code. Not a generalist assistant — specialists. Each agent

## 星数曲线

```mermaid
xychart-beta
    title "tonone-ai/tonone 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-19"]
    y-axis "stars" 81 --> 88
    line [82, 83, 84, 85, 86, 87, 87]
```

2026-11-20 82 → 2026-12-19 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `80e0a3dcec24` · [字段定义](../../DATASET.md)*
