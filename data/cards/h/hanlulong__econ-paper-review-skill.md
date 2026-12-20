# hanlulong/econ-paper-review-skill

⭐ 46 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/hanlulong/econ-paper-review-skill) · [官网](https://openecon.ai) · 个人维护 · 中文 README

**给经济学论文生成审稿式评审报告与修改计划的 Agent Skill**

econ-review 是一个可安装到 Claude Code 和 Codex 的 Agent Skill：以期刊审稿人的方式读取论文，检查识别策略、表格、证明、数字、引用与写作，输出含总体评估、逐条详细评论（含原文引证与建议）的 PDF/Markdown 审稿报告，以及一份可交给 agent 执行的带优先级修改计划。为抑制编造评论，内置对评论的来源核对、自我反驳筛选与文献在线核查；提供 quick 与 full 两种模式，full 模式常需 30 分钟以上。许可为 PolyForm Noncommercial，限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出排版 PDF 审稿报告与可直接交给 agent 执行的修改计划
- 评论先经自我反驳筛选与来源核对，最多 100 条实质评论与 30 条编辑评论
- 对新颖性与引用声明做在线文献核查
- quick/full 双模式，覆盖实证、结构、理论等经济学论文类型

## 适用场景

- 投稿前让 AI 先出一份严苛的审稿式意见
- 拿到修改计划后交给 agent 逐条修订论文
- 核查论文中的表格数字与引用是否站得住

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: `econ-review` is an Agent Skill for Claude Code and Codex. It reads your paper the way a careful journal referee wo
> L155: > **A full review often takes 30 minutes or longer**, and a long or technical paper with live literature verificat

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/econ-paper-review-skill 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 35 --> 47
    line [36, 37, 39, 41, 42, 43, 44, 45, 46, 46]
```

2026-11-21 36 → 2026-12-20 46（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `87de176aee94` · [字段定义](../../DATASET.md)*
