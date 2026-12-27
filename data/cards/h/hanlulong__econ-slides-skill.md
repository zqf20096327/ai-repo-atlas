# hanlulong/econ-slides-skill

⭐ 41 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hanlulong/econ-slides-skill) · [官网](https://openecon.ai) · 个人维护

**把经济学论文转成 Beamer 演讲幻灯与计时讲稿的 Agent Skill**

econ-slides 是面向 Claude Code 与 Codex 的 Agent Skill 插件：输入经济学论文 PDF 与演讲时长，生成 Beamer 幻灯（.tex/.pdf）、可打印的计时讲稿与讨论人（discussant）幻灯；也可编辑已有 deck、调整时长与场合。机制上通过 round.py 编译、check_deck.py 检查编译后 PDF（缺字、溢出、坏引用等 9 类阻断项），并让 agent 按页面图像逐页复核。依赖 Python 3.10+、XeLaTeX 发行版，可选 PyMuPDF。不生成 PowerPoint/Keynote 格式，PDF 无无障碍标签。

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

- 论文到演讲：几分钟到 90 分钟时长，先给标题与幻灯清单再起草
- 检查编译后 PDF：9 类阻断项（compile-error、edge-overflow 等）与多轮自查
- 计时讲稿按幻灯点击推进，附常见问题应答
- 保留被删幻灯与旧版本目录，改动以提案形式暂存

## 适用场景

- 为学术会议准备 20-30 分钟的论文报告幻灯
- 求职市场演讲（job-market talk）的初稿生成与压缩改版
- 做讨论人时快速生成对他人论文的评论幻灯
- 在 Overleaf 上继续编辑生成的 deck

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L17: `econ-slides` is an Agent Skill for Claude Code and Codex. It turns a paper into
> L26: - **Paper to talk.** Give it the paper and the length, from a few minutes to a

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/econ-slides-skill 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-27"]
    y-axis "stars" 34 --> 42
    line [35, 36, 37, 38, 40, 41, 41]
```

2026-11-28 35 → 2026-12-27 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ba424ddaec6b` · [字段定义](../../DATASET.md)*
