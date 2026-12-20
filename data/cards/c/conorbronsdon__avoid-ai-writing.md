# conorbronsdon/avoid-ai-writing

⭐ 6,822 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**供 AI agent 审计并改写文本、去除 AI 写作痕迹的技能**

一个目录式 agent 技能（SKILL.md + 规则目录），用于检测并改写英文文本中的 AI 写作模式。内置检测器按 13 类模式打分（0-100），规则覆盖 78 个模式类别与 116 词条替换表，分 4 种模式：rewrite（默认，最多两轮编辑并验证）、detect（仅标记）、edit（原位最小编辑）、structure（只审结构不出分）。支持 5 种语气 voice profile 与 --receipt 编辑记录。仅适用于英文，声明为'信号而非证明'，不得单独用于对人的判定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 种模式：rewrite/detect/edit/structure，编辑轮数上限可用 --iterate 控制
- 116 词条三级替换表 + 78 个模式类别，目录在 CI 中强制核对
- 5 种语气 voice profile，支持 Write Like Me 自定义样例
- 可安装到 Claude Code、Codex、OpenClaw、Cursor、Hermes 等多个 agent 平台

## 适用场景

- 发布博客或 newsletter 前去除草稿中的 AI 腔
- 只扫描不改动地审计既有文案中的 AI 痕迹
- 按语气档案让改写后的文字保持特定风格

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A portable writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. A
> L21: - **Rewrite** (default) — flags AI patterns, applies up to two editing passes, verifies the result when possible, a

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5663 --> 6927
    line [5768, 5849, 5978, 6107, 6311, 6347, 6380, 6404, 6423, 6447, 6491, 6509, 6531, 6541, 6566, 6587, 6627, 6658, 6677, 6696, 6705, 6733, 6747, 6778, 6797, 6822]
```

2026-11-21 5,768 → 2026-12-20 6,822（+1,054）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1fdcf7dba7a9` · [字段定义](../../DATASET.md)*
