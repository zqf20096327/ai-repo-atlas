# forjd/better-writing

⭐ 67 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/forjd/better-writing) · [官网](https://skills.sh/forjd/better-writing) · 个人维护

**给 coding agent 用的英文文风改写技能：去 AI 腔、保留事实**

一个可安装到 Claude Code、Codex、Cursor 等 agent 的写作技能（SKILL.md + 参考文档，约 12,000 词指令），用于改写、起草和审阅散文：以用户写作样本作为声音基准，按体裁调节直接度/温度/密度等参数，识别 AI 腔模式与 slop 结构并改写；带防编造护栏——缺失事实用占位符而非虚构数字；附评估工具链（fixtures、checker、真实模型 runner）。明确不以绕过 AI 检测器为目标。README 声明已停止维护，推荐同作者的 Blue Pencil 替代。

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

- 以用户写作样本为声音基准，按体裁设置 dials 而非一刀切规则
- preflight 保全检查禁止虚构事实，缺失数据改为占位符或提问
- 自带评估 harness：已知 tells 的 fixtures + checker + 真实模型 runner
- 支持 skills.sh CLI、Claude Code 插件市场与手动复制三种安装方式

## 适用场景

- 让 Claude Code/Codex 改写邮件、报告、文档，去掉 AI 腔
- 营销与产品文案去模板化改写
- 用自己的写作样本校准 agent 的文风

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent skill for prose that sounds clear, specific, and human.
> L43: Better Writing is an agent skill for rewriting, drafting, and reviewing prose. Most de-slop skills delete AI tells 
> L233: Agents load `SKILL.md` on every trigger. It tells them to read `references/ai-writing-patterns.md` and `references

## 星数曲线

```mermaid
xychart-beta
    title "forjd/better-writing 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 58 --> 69
    line [59, 61, 63, 64, 65, 66, 67, 68, 66, 67, 67]
```

2026-11-21 59 → 2026-12-20 67（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `91785148ea91` · [字段定义](../../DATASET.md)*
