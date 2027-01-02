# conorbronsdon/avoid-ai-writing

⭐ 7,132 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**供 AI agent 使用的写作审计技能：检测并改写 AI 腔文本**

一个以 SKILL.md 形式分发的 agent 技能，读取草稿后按 P0/P1/P2 严重度检出 AI 写作模式，用草稿中已有的事实改写、自审并追加一次编辑，最后报告改动与待核查项。支持 rewrite/detect/edit/structure 四种模式与 voice-profile、context 严格度等选项；内置检测引擎按 59 类统计信号打分，目录含 78 个模式类别与 116 条替换词表。仅针对英文校准，明确声明其判定是信号而非作者身份证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- detect-only、原地编辑与结构审查三种附加模式
- 78 个模式类别目录加 116 条三档词替换表，CI 校验条目数
- 内置检测引擎对段落输出 13 类模式标记与 0-100 分数
- 支持 voice-profile 与按受众（linkedin/技术博客/投资人邮件）设定严格度

## 适用场景

- 发布前清理博客或 LinkedIn 帖子中的 AI 写作痕迹
- 用 detect 模式扫描草稿但不改写
- 按自家风格规范审计团队文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. Give it a 
> L16: 1. **Finds** the patterns that make writing read as AI-generated, graded by severity (P0, P1, P2).

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6447 --> 7194
    line [6509, 6531, 6541, 6566, 6587, 6627, 6658, 6677, 6696, 6705, 6733, 6747, 6778, 6797, 6822, 6841, 6856, 6861, 6898, 7023, 7048, 7067, 7073, 7107, 7119, 7132, 7132]
```

2026-12-04 6,509 → 2027-01-02 7,132（+623）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `dd50b7225682` · [字段定义](../../DATASET.md)*
