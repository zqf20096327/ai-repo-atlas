# cLin-c/paper-skill

⭐ 169 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cLin-c/paper-skill) · 个人维护 · 中文 README

**给中文科研作者的英文论文投稿 AI 提示词技能包**

一个面向 Claude Code/Codex 等 slash-command 平台的技能包，内含 88 条论文提示词与可执行 Python 工具，把中文初稿、实验结果、图表和参考文献转换为英文投稿材料。核心机制是 claim–evidence map 与引用核验（Crossref/OpenAlex），对未核验内容标记 UNVERIFIED，输出 READY/READY_WITH_WARNINGS/NOT_READY 就绪状态，并明确拒绝编造数据与 DOI。可选核验工具需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 88 条论文体系八步提示词，覆盖故事线到投稿排版
- claim–evidence map 与 VERIFIED/UNVERIFIED 标记机制
- Crossref/OpenAlex 核验 DOI、标题与年份
- paper_skill_gate.py 等本地可执行门控工具与公开 benchmark

## 适用场景

- 把中文论文初稿改写为可核查的英文投稿稿
- 投稿前核验引用、图表数字与正文一致性
- 生成审稿回复（Rebuttal）与 Cover Letter
- 按期刊官方要求生成投稿清单与声明

## 场景标签

`提示工程` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5: > 面向中文科研作者的 evidence-first 英文投稿工作流。
> L40: 它不是“帮我写得更像论文”的提示词合集。它把论文视为一套可追踪的主张、证据、引用、图表和投稿要求，并明确拒绝编造数据、实验、DOI、政策与修改位置。
> L131: ## 论文体系八步能力（88条提示词）

## 星数曲线

```mermaid
xychart-beta
    title "cLin-c/paper-skill 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 152 --> 170
    line [153, 154, 155, 156, 157, 161, 162, 163, 164, 166, 167, 169, 169]
```

2026-12-02 153 → 2026-12-31 169（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ae884b4f87a2` · [字段定义](../../DATASET.md)*
