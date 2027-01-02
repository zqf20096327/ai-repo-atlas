# pHEnoMEnoN-Cheng/deslop

⭐ 4 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/pHEnoMEnoN-Cheng/deslop) · 个人维护 · 中文 README

**给中文写作者的 AI 味文本检测与改写指令生成工具**

基于 29 条确定性规则的 CLI 工具，扫描 Markdown 文本在用词、节奏、具体性、结构、人味五个维度的 AI 写作特征，输出 0-100 评分与逐条问题定位，全程无需模型与 API key、数据不出本机。配套 slop_brief.py 生成禁止编造事实的改写任务书，并打包为 SKILL.md 供 agent 按工作流执行（扫描-改写-复扫）。限制：正式文体天然低分、短文本规则放宽、无法识别刻意模仿人味的文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 条可解释规则、5 维度加权评分，每分可追溯到具体规则
- 无模型、无 API key、纯标准库实现，结果确定性可复现
- 单规则封顶与共现封顶双护栏防止分数失真
- 打包为 SKILL.md 技能，支持 Claude Code / Cursor 等读取 SKILL.md 的 agent

## 适用场景

- 投稿或求职前扫描稿件，定位并改掉 AI 味表达
- 让 agent 按改写任务书重写文档并复扫验证
- CI 中批量检测文本并按 --fail-under 阈值拦截
- 为引擎编写新规则并配套正反校准样例

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: No model. No API key. No upload. 29 rules, one deterministic score, every point traceable to a line of code.
> L86: |用词 Lexicon|26|cliché openers, empty intensifiers, jargon, hedges, English AI words|
> L64: deslop is packaged as a `SKILL.md` skill, so an agent can pick it up and follow the

## 星数曲线

```mermaid
xychart-beta
    title "pHEnoMEnoN-Cheng/deslop 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `83fe75e716f5` · [字段定义](../../DATASET.md)*
