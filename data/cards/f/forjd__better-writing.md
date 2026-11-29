# forjd/better-writing

⭐ 64 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/forjd/better-writing) · [官网](https://skills.sh/forjd/better-writing) · 个人维护

**让 AI agent 写出清晰、具体、有人味文字的 agent 技能**

以 SKILL.md 形式分发的 agent 技能，供 Claude Code、Codex、Cursor 等支持 skills 的 agent 调用，用于改写、起草与审阅散文。机制上以用户提供的写作样本作为文风依据，按体裁调节直接度、温度、密度等参数；审计 AI 常见写作套路时带误报白名单；通过预检与护栏禁止编造事实，缺失信息改为占位符或提问。明确声明降低 AI 检测分数不是目标。附带评测工具集（固定样本、检查器、真实模型 runner）与 Claude Code 插件市场安装方式。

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

- 用户写作样本作为文风依据，按体裁调节直接度/温度/密度/打磨度参数
- 护栏禁止编造：缺失事实以占位符或提问呈现，不虚构数字与轶事
- 附带评测 harness：固定样本、检查器与真实模型 runner
- 支持 npx/bunx CLI、Claude Code 插件市场与手动复制三种安装方式

## 适用场景

- 让 agent 改写听起来过于模板化、冗长或像 AI 写的邮件与文档
- 以自己的写作样本为参考，让 agent 按个人文风润色文章
- 审阅落地页文案、发布公告等营销文本中的 AI 套路表达

## 场景标签

`AI 写作` `提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent skill for prose that sounds clear, specific, and human.
> L13: Any agent that reads skills (Claude Code, Codex, Cursor, and others):

## 星数曲线

```mermaid
xychart-beta
    title "forjd/better-writing 星数(近 15 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 44 --> 65
    line [45, 47, 49, 50, 52, 45, 55, 56, 57, 58, 59, 61, 63, 64, 64]
```

2026-10-27 45 → 2026-11-29 64（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8126e5bd5bd5` · [字段定义](../../DATASET.md)*
