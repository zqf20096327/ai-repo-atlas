# anton-abyzov/specweave

⭐ 179 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anton-abyzov/specweave) · [官网](https://spec-weave.com) · 个人维护

**让多个 AI 编码代理通过 git 规格接力交接的 CLI**

以 CLI 形式提供的规格驱动开发工具：将规格（spec.md）、任务与完成证据（ledger.jsonl）存于 git，供 Claude Code、Codex、Cursor、Copilot 等编码代理接力使用。核心机制包括 handoff/pickup 跨工具交接、auto-handoff 用量阈值自动交接、task done 命令拒绝失败测试并记录证据、七项核心加四项可选技能（术语表、Jira/Azure DevOps 同步等）。需 Node.js 20.12.0+，npm 全局安装，MIT 许可，另有配套桌面应用 Persi。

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

- "hand off"/"pick up" 两个词实现跨工具、跨账号、跨机器的任务交接
- task done --run 拒绝失败测试，退出码与输出尾部存入 ledger 作为完成证据
- 七项核心技能 + 四项可选技能，通过插件或项目副本暴露给编码代理
- 可选同步 GitHub（一等支持）、Jira 与 Azure DevOps

## 适用场景

- 会话 token 用尽时把任务交接给另一个 AI 工具或账号继续
- 多个代理并行开发不同任务，通过提交的文件协调
- 团队需要合规审计轨迹与规格化的验收标准

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Intent-first development: settle what you want before the code, hand the work between Claude, Codex, Grok and any o
> L79: The CLI is the product and runs in any tool or in CI. The skills expose it to coding agents: the plugin answers to 

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/specweave 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-24"]
    y-axis "stars" 172 --> 181
    line [173, 175, 176, 177, 178, 179, 180, 179, 180, 179, 179]
```

2026-11-25 173 → 2026-12-24 179（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cf2b3215497a` · [字段定义](../../DATASET.md)*
