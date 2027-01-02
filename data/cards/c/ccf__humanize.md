# ccf/humanize

⭐ 11 · Python · MIT · 推送 2026-09-14 · [GitHub](https://github.com/ccf/humanize) · [官网](https://github.com/ccf/humanize) · 个人维护

**审计并改写文本中 AI 写作痕迹的 agent 技能**

以 Agent-Skills 形式发布的写作技能：依据 13 项学术研究整理的 AI 写作特征清单，配合一个仅用标准库实现的扫描器统计句长变异等指标，对草稿输出审计表（特征、原文引证、基线数据），随后在保留作者声音与事实的前提下改写，支持审计模式与小说模式。可在 Claude Code、Codex、Cursor、Hermes Agent、Claude Desktop 等多种 harness 中安装调用，扫描器仅需 Python 3.9+，无其他依赖。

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

- 基于 13 项研究的 AI 写作特征清单，每个标记附原文引证与基线数据
- 标准库实现的扫描器统计模型无法目测的指标（句长变异等）
- 审计+改写双输出：before/after 指标与可逆的增补选项清单
- 支持 Claude Code/Codex/Cursor/Hermes/Claude Desktop 多 harness 安装

## 适用场景

- 改写业务报告中的 AI 套话同时保留语气
- 审校小说草稿中的 AI 叙事模式
- 让 Claude 在起草文本时自动自检输出

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: An agent skill that audits prose for the tells of AI writing and rewrites them
> L59: **Automatically.** The skill activates whenever Claude drafts or edits prose.
> L74: preserved, the rewrite, before/after metrics, and a list of any additive

## 星数曲线

```mermaid
xychart-beta
    title "ccf/humanize 星数(近 4 点)"
    x-axis ["2026-10-23", "2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 10, 11, 11]
```

2026-10-23 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a1bdaafdd535` · [字段定义](../../DATASET.md)*
