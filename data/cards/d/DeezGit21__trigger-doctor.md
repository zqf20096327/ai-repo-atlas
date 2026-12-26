# DeezGit21/trigger-doctor

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/DeezGit21/trigger-doctor) · 个人维护

**Hermes Agent 技能：扫描并修复永不触发的技能触发条件**

作为 Hermes Agent 的一个 skill 运行：扫描本地技能库，检测 9 类触发缺陷（名称前缀描述、platforms 排除宿主 OS、frontmatter 损坏、占位符描述等），按 .usage.json 的真实使用频次排序发现项；随后按 'Use when 情境 — 能力' 模式逐个重写 description，并从用户历史会话中采集其真实用词。扫描器为纯 stdlib Python，可脱离 agent 独立运行并输出 JSON 报告，退出码适配 cron/CI。仅针对 Hermes SKILL.md 格式。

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

- 检测 9 类触发缺陷，按真实使用频次排序发现项
- 基于用户历史会话词汇重写 description（前 60 字符前置触发语）
- stdlib-only Python 扫描器可独立运行，支持 JSON 输出与 CI 退出码
- 扫描只读，重写需逐个技能人工/agent 审核

## 适用场景

- 排查安装后从未被 agent 触发的技能
- 定期对技能库做触发条件卫生检查
- 在 CI/cron 中自动化扫描技能库并报告硬性缺陷

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A Hermes Agent skill that finds the skills in
> L72: The scanner is stdlib-only Python and works by itself:
> L133: The scanner targets the Hermes SKILL.md convention (frontmatter with `name`, `description`,

## 星数曲线

```mermaid
xychart-beta
    title "DeezGit21/trigger-doctor 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-13", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-07 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d3dd290d4554` · [字段定义](../../DATASET.md)*
