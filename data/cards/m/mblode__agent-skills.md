# mblode/agent-skills

⭐ 242 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/mblode/agent-skills) · [官网](https://blode.co/agent-skills) · 个人维护

**给编码 agent 的按需技能包：UI 审计、写作、PR 审查与发布**

面向编码 agent 的技能集合，按架构、设计、写作、质量、发布、创作六类组织，共 20 余个技能：如 ui-design 提供截图转标记与 UX 审计、typography-audit 含 78 条排版规则、tidy 做 diff/PR 审查、autoship 处理 changesets 发布。通过 npx skills 命令安装，可指定注入到 codex、claude-code 等 agent；另附面向人类的 Taste Training 课程（首单元免费）。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个类别共 20+ 技能，覆盖架构、设计、写作、质量、发布、创作
- npx skills add 一条命令安装并指定目标 agent（codex/claude-code）
- 量化审计规则：typography-audit 78 条、dx-audit 38 条、ax-audit 24 条
- tidy 审查按 confirmed/plausible 分级，默认仅报告、可选 apply 落地修复

## 适用场景

- 让编码 agent 按规则审计 UI、排版与可访问性
- 为 PR/代码差异生成结构化审查报告
- 自动化 changesets 发布与 CI 流程加速
- 为 Claude Code/Codex/Cursor 统一仓库级 AGENTS.md 指令

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: UI audits, typography, docs, PR review, and releases. On-demand skills for coding agents.
> L17: npx skills add mblode/agent-skills -g --agent codex claude-code -y

## 星数曲线

```mermaid
xychart-beta
    title "mblode/agent-skills 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 184 --> 245
    line [189, 193, 194, 198, 201, 202, 203, 209, 210, 211, 215, 216, 220, 223, 226, 227, 229, 231, 236, 239, 240, 240]
```

2026-11-08 189 → 2026-12-08 240（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c78356e9fea8` · [字段定义](../../DATASET.md)*
