# anton-abyzov/specweave

⭐ 179 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/anton-abyzov/specweave) · [官网](https://spec-weave.com) · 个人维护

**给 AI 编码代理用的规格驱动 CLI：交接与完成证明存于 git**

以 npm 包分发的 CLI 工具，把规格（spec.md）、任务与完成证明（ledger.jsonl）以增量文件夹形式存入 git；提供 handoff/pickup 命令在不同工具、账号、机器或云会话间交接任务，task done 需通过测试命令并记录证据，verify/review 运行测试与跨模型审查。init 写入 AGENTS.md 与 CLAUDE.md，技能以插件或项目副本暴露给代理；可选技能支持 GitHub、Jira、Azure DevOps 同步。需 Node.js 20.12.0+，无后台常驻进程。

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

- hand off / pick up 两词完成跨工具、账号、机器的任务交接
- task done 拒绝失败测试并把退出码与输出尾部存入 append-only 账本
- 7 个核心技能 + 4 个可选技能，同一技能覆盖 Claude Code、Codex、Grok
- auto-handoff 在接近用量上限时自动交接；report 生成 HTML 时间线

## 适用场景

- 在同一功能开发中把工作从 Claude Code 交接到 Codex 继续
- 多代理并行开发时通过账本文件协调任务认领与关闭
- 需要合规审计轨迹的开发团队记录每个增量的证据

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6:  Intent-first development: settle what you want before the code, hand the work between Claude, Codex, Grok and any o
> L21: `init` writes `AGENTS.md` (read by Codex, Grok, Cursor, Gemini and Copilot), a two-line `CLAUDE.md` that imports it

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/specweave 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 171 --> 181
    line [172, 173, 175, 176, 177, 178, 179, 180, 179, 180, 179, 179]
```

2026-11-18 172 → 2026-12-17 179（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bbfc2228ff3a` · [字段定义](../../DATASET.md)*
