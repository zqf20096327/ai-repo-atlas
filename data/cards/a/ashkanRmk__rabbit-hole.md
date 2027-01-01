# ashkanRmk/rabbit-hole

⭐ 3 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ashkanRmk/rabbit-hole) · [官网](https://skills.rahmani.dev/) · 个人维护 · 中文 README

**给 Claude Code 与 Codex 的两个 agent 技能：探索想法与导师式学习**

Rabbit Hole 提供两个面向 Claude Code 与 Codex 的技能包，各为几页指令文本、彼此独立。Explore 充当有自身观点的思考伙伴，在动手实现前与用户推演想法，会提出反对意见，笔记存为 IDEA.md；Master 充当导师，从用户现有做法出发教学，以 Markdown 笔记（Overview.md/Review.md/Progress.md）记录练习与掌握程度，需 Python 3.8+ 生成笔记。两者都会向文件夹写入 Markdown 文件，指令本身不被强制执行，README 说明效果未经真人测量验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Explore：带独立观点的思考伙伴，笔记存为 IDEA.md 可跨会话续用
- Master：按用户行为判定掌握程度，笔记为纯 Markdown、可在 Obsidian 使用
- 一条 curl+git 安装脚本，仅需 Git，支持 Claude Code 与 Codex 两种调用方式
- README 公布模拟评测结果与已知局限（含盲评输给普通提示词的实验）

## 适用场景

- 有一个未成熟的点子，想在动手前与 AI 推演并听取反对意见
- 想系统性学会一项技能，需要能跨会话跟踪进度的导师式陪练
- 在 Claude Code 与 Codex 之间切换时延续同一份思考/学习笔记

## 场景标签

`提示工程` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L7: Two skills for Claude Code and Codex. Each is a few pages of instructions, and each works without the other.
> L13: |**It keeps**|`IDEA.md`, so you can carry on another day|A notebook you read, practise and review in: `Overview.md`

## 星数曲线

```mermaid
xychart-beta
    title "ashkanRmk/rabbit-hole 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `70228cd14423` · [字段定义](../../DATASET.md)*
