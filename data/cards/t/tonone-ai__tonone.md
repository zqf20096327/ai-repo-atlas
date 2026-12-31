# tonone-ai/tonone

⭐ 87 · Go Template · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tonone-ai/tonone) · [官网](https://second.tonone.ai) · 组织维护

**给独立创始人的 Claude Code 专家 agent 团队插件（140 agent/576 skills）**

开源插件，将 140 个领域专家 agent（分 15 个团队：工程、产品、增长、法务、财务等）与 576 个技能装入 Claude Code 等编码 CLI。用户向工程 lead Apex 描述要构建的内容，由其给出 S/M/L 分层方案，列出各层涉及的专家与成本后执行。通过 claude plugin 安装，另支持 GitHub Copilot CLI、Grok Build、Codex、Cursor、Antigravity、Capy（部分路径标注 untested），并提供 Mac 原生应用与 iPhone 远程控制。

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

- 140 个专家 agent 分 15 个团队，每个 agent 深耕一个领域并共享上下文
- Apex lead 将任务分层（S/M/L/XL）并列出涉及专家与成本后再运行
- 多宿主支持：Claude Code、Copilot CLI、Grok Build、Codex、Cursor、Antigravity、Capy
- tonone-core 精简版（15 agent/85 skills，约 5,600 tokens 上下文）

## 适用场景

- 独立开发者用一组专家 agent 完成工程、产品、营销等全流程任务
- 接手遗留代码库时并行侦察，了解系统全貌
- 按项目需求裁剪 agent 名册以控制上下文开销

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 140 specialist agents in 15 teams, plus 576 skills, for Claude Code, GitHub Copilot CLI, Grok Build, Codex, Cursor, 
> L36: Tonone is an open-source AI team you install into Claude Code. Not a generalist assistant — specialists. Each agent
> L63: Copilot CLI reads the same `.claude-plugin/marketplace.json`, so the install has the same shape (checked on Copilot

## 星数曲线

```mermaid
xychart-beta
    title "tonone-ai/tonone 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-31"]
    y-axis "stars" 83 --> 88
    line [84, 85, 86, 87, 87]
```

2026-12-02 84 → 2026-12-31 87（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a8c1c4233ee3` · [字段定义](../../DATASET.md)*
