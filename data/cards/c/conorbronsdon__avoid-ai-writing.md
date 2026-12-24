# conorbronsdon/avoid-ai-writing

⭐ 7,023 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**面向 AI agent 的英文写作模式审计与改写技能包**

一个目录式 agent skill，检测并改写内容中的 AI 写作模式（"AI-isms"），附带检测器 CLI 与浏览器 playground。提供 Rewrite/Detect/Edit/Structure 四种模式，内置 13 类模式检测、116 条三档词替换表与 78 个模式类别，支持 voice profile 与 --iterate 编辑轮数上限。规则与检测器针对英文校准。MIT 许可，可通过 git clone、npm/clawhub、插件市场等方式安装到 Claude Code、Codex、OpenClaw 等目录式 agent。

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

- 四种模式：Rewrite/Detect/Edit/Structure，支持 --iterate 1|2 编辑轮数控制
- 116 条三档词替换表与 78 个模式类别，附检测器打分
- 可选 voice profile（casual/professional/technical/warm/blunt）与 --receipt 编辑回执
- 浏览器离线 playground，文本留在浏览器内

## 适用场景

- 让 Claude Code 等 agent 清理文章中的 AI 腔调
- 只检测不改写，审计草稿中的 AI 写作痕迹
- 在浏览器里离线检查一段英文是否带 AI 模式

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A portable writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. A

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6028 --> 6977
    line [6107, 6311, 6347, 6380, 6404, 6423, 6447, 6491, 6509, 6531, 6541, 6566, 6587, 6627, 6658, 6677, 6696, 6705, 6733, 6747, 6778, 6797, 6822, 6841, 6856, 6861, 6898]
```

2026-11-25 6,107 → 2026-12-24 6,898（+791）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e30f07e45ce5` · [字段定义](../../DATASET.md)*
