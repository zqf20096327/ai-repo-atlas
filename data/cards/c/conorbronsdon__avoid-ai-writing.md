# conorbronsdon/avoid-ai-writing

⭐ 6,566 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**给 AI agent 用的写作审查技能：检测并改写 AI 腔文本**

以 SKILL.md 目录形式分发的 agent 技能，用于审查并改写英文文本中的 AI 写作模式。提供四种模式：Rewrite（默认，最多两轮编辑后返回单一终稿）、Detect（仅标记不改写）、Edit（原地最小修改，拒绝处理代码与配置）、Structure（仅报告结构问题）。内置检测引擎按 13 类模式打分，配套 116 条分三档的词替换表与 77 类模式目录，支持五种可选语气档案与 --iterate 编辑轮数上限。通过插件市场、git clone、npx 等方式装入 Claude Code、Codex、OpenClaw 等多个 agent 宿主。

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

- 四种模式：Rewrite/Detect/Edit/Structure，均返回单一结果或报告
- 116 条三档词替换表 + 77 类模式目录，CI 中对目录计数做校验
- Cursor 移植版无检测器，仅靠模型执行
- README 明确声明结果为信号而非作者判定依据

## 适用场景

- 发布前扫描博客或帖子里的 AI 腔表达
- 让 agent 以 Detect 模式审计不想被改动的文档
- 以 Structure 模式检查文章的论点组织与跑题情况

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A portable writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. A
> L21: - **Rewrite** (default) — flags AI patterns, applies up to two editing passes, verifies the result when possible, a

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5383 --> 6673
    line [5490, 5553, 5580, 5610, 5620, 5637, 5663, 5679, 5707, 5732, 5754, 5768, 5849, 5978, 6107, 6311, 6347, 6380, 6404, 6423, 6447, 6491, 6509, 6531, 6541, 6566, 6566]
```

2026-11-08 5,490 → 2026-12-08 6,566（+1,076）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f996391f81aa` · [字段定义](../../DATASET.md)*
