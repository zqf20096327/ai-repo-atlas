# conorbronsdon/avoid-ai-writing

⭐ 6,423 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**面向 AI agent 的去 AI 味写作审计与改写 Skill**

一个可安装到 Claude Code、Codex、OpenClaw、Hermes 等 agentskills.io 兼容 agent 的目录式写作 Skill：检测并改写文本中的 AI 写作模式，内置检测器按 13 类标志打分、覆盖 77 个模式类别与 116 条三级词条替换表。提供 Rewrite/Detect/Edit/Structure 四种模式、可选语气 profile 和编辑轮数上限（--iterate）。规则与检测器针对英文校准；作者声明其输出是信号而非作者身份证明，不可单独用于学术诚信等判定。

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

- 四种模式：Rewrite（默认，最多两轮编辑）、Detect（只检不改）、Edit（原地最小改动）、Structure（只报告结构检查）
- 内置检测器按 13 类模式打分，77 个模式类别由 CI 强制校验
- 116 条三级词条替换表 + 10 条 Tier 3 短语，每条给出具体替代词
- 支持语气 profile（casual/professional/technical/warm/blunt）与 --iterate 编辑轮数控制

## 适用场景

- 发布前扫描博客或文章中的 AI 写作痕迹
- 只审计不改动地检查不想被修改的草稿
- 让 agent 以指定语气改写英文文案
- 审查文章的行文结构与论点展开

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A portable writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. A
> L62: Use a plugin install or clone the repository into your agent's skills directory. Keep `SKILL.md` with `references/p

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 5102 --> 6543
    line [5278, 5296, 5321, 5339, 5347, 5361, 5222, 5490, 5553, 5580, 5610, 5620, 5637, 5663, 5679, 5707, 5732, 5754, 5768, 5849, 5978, 6107, 6311, 6347, 6380, 6404, 6423]
```

2026-10-28 5,278 → 2026-11-30 6,423（+1,145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3d894e042c39` · [字段定义](../../DATASET.md)*
