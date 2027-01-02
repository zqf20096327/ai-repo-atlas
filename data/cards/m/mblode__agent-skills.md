# mblode/agent-skills

⭐ 282 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mblode/agent-skills) · [官网](https://blode.co/agent-skills) · 个人维护

**为编程 agent 提供代码审查、设计审计、发布流程等按需技能集**

面向 Codex、Claude Code 等编码 agent 的技能（skills）集合，覆盖架构设计、UI/排版审计、文档写作、质量审计（AX/DX/SEO/测试）、PR 审查与发布等约 25 个技能，通过 bunx/npx 的 skills 安装器全局安装，可同时对接多个 agent。还提供面向人类的 Taste Training 课程用于识别与修复 AI 生成质量问题。MIT 许可，部分技能依赖 Cloudflare/Vercel/Next.js 等生态工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25+ 技能覆盖架构、设计、写作、质量、发布全流程
- 一条 bunx/npx 命令为 Codex 与 Claude Code 等多个 agent 安装
- UI 审计含 9 项浏览器探针与 78 条排版规则
- PR 审查按 confirmed/plausible 分级输出 file:line 结论

## 适用场景

- 给编码 agent 加装 UI/排版/可访问性审计技能
- 自动化 PR 审查与发布流程（changesets、CI 监控）
- 让 Claude Code、Codex、Cursor 读取同一份仓库指令

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: UI audits, typography, docs, PR review, and releases. On-demand skills for coding agents.
> L12: bunx skills add mblode/agent-skills -g --agent codex claude-code -y

## 星数曲线

```mermaid
xychart-beta
    title "mblode/agent-skills 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 226 --> 286
    line [231, 236, 239, 240, 242, 244, 245, 246, 248, 249, 250, 252, 254, 256, 259, 262, 265, 268, 270, 273, 274, 279, 281, 281]
```

2026-12-04 231 → 2027-01-02 281（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `154958695478` · [字段定义](../../DATASET.md)*
