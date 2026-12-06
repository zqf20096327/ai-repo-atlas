# forjd/better-writing

⭐ 65 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/forjd/better-writing) · [官网](https://skills.sh/forjd/better-writing) · 个人维护

**为 AI agent 提供清晰、具体、有人味文风的写作改写技能**

一个供 Claude Code、Codex、Cursor 等可加载技能的 agent 使用的 SKILL.md 写作技能，用于改写、起草和审阅散文：去除 significance inflation、vague attribution、slop 结构等 AI 写作痕迹。核心机制包括以用户写作样本作为风格基准的 voice 校准、按文体调节的 directness/warmth/density/polish 旋钮、禁止编造事实的 guardrails 与 preflight 检查（缺失事实用占位符标注），并自带含 fixtures/checker/model runner 的评估工具。明确声明不以绕过 AI 检测器为目标。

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

- 以用户写作样本为风格基准，按文体设置 directness/warmth/density/polish 旋钮
- 事实保全 guardrails：缺失信息标注占位符而非编造
- 附 evaluation harness（fixtures、checker、model runner）
- 可经 skills.sh CLI、Claude Code 插件或手动复制安装

## 适用场景

- 让 agent 改写邮件、报告、文案中听起来像 AI 生成的段落
- 在保持作者个人文风的前提下做润色编辑
- 检查营销文案中的套话与空洞修饰

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent skill for prose that sounds clear, specific, and human.
> L5: Agent Skill
> L36: Better Writing is an agent skill for rewriting, drafting, and reviewing prose. Most de-slop skills delete AI tells 

## 星数曲线

```mermaid
xychart-beta
    title "forjd/better-writing 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-06"]
    y-axis "stars" 43 --> 67
    line [45, 55, 56, 57, 58, 59, 61, 63, 64, 65, 65]
```

2026-11-06 45 → 2026-12-06 65（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `125893ca206b` · [字段定义](../../DATASET.md)*
