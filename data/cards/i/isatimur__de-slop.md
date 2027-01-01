# isatimur/de-slop

⭐ 11 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/isatimur/de-slop) · [官网](https://de-slop-ai.vercel.app/) · 个人维护

**给 AI 工具用户的去 AI 腔写作技能：检测并改写 AI 味文本**

一个可移植的 Claude Code 技能，同时提供两种形态：零依赖的 CLI/浏览器检测器只做确定性正则匹配，输出 slop 候选与可选评分带；技能/适配器形态跑完整循环——预标记、按 humanness 评分标准逐段判定、区分可改写与空洞段落、在保真约束下改写、自评迭代（上限 3 轮）、输出三段式报告。改写需人工确认才生效，空洞片段只标记不编造。可通过 npx 安装到 60+ 编码代理，或粘贴 PROMPT.md 到任意聊天机器人。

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

- 确定性正则预标记器 + 模型侧判定的两段式流水线
- 保真优先：只削减对冲措辞，空洞段落标记而非编造
- 单源 SKILL.md 生成多代理适配器，覆盖 60+ 工具
- 零依赖，仅用 Python 标准库（3.9–3.13）

## 适用场景

- 把 AI 生成或 AI 润色过的文档改写得更像人写的
- 在提交或发布前批量检测 Markdown 文件中的 AI 写作特征
- 给不同编码代理统一安装同一套写作规范技能

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L18: |**Skill / adapters / paste `PROMPT.md`**|Full loop: judge → triage → rewrite or flag hollow → report|Silent overwr
> L60: It detects the tells of machine-flavored writing (empty hedging, listicle stems,
> L62: fixable parts toward a real point of view, self-scores against an embedded rubric,

## 星数曲线

```mermaid
xychart-beta
    title "isatimur/de-slop 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5414388a5a6a` · [字段定义](../../DATASET.md)*
