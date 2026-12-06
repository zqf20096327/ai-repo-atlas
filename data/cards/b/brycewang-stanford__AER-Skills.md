# brycewang-stanford/AER-Skills

⭐ 63 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/brycewang-stanford/AER-Skills) · 个人维护 · 中文 README

**面向经济学研究者的 AER 投稿全流程 agent skill 栈**

供 Claude Code / Codex 等编码 agent 使用的 15 个 skill 包，覆盖经济学稿件从选题、文献定位、识别策略、正文与引言写作、表图规范，到投稿前一致性审计、模拟审稿、AEA 复现包与 R&R 回复信的流程。关键机制包括 12 步带门工作流、Crossref 引用核验的 groundedness 硬门、47 条数值断言的可运行 demo，以及由 CI 强制的质量校验（make preflight 等）。以 Claude Code 插件或 git clone 脚本安装。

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

- 15 个 skill 覆盖选题到 R&R 全生命周期，安装后自包含
- 引用 groundedness 门：每条引用解析到 Crossref 验证的 bib 条目
- 20 个可运行数值 demo，47 条 NUMERIC-CHECK 断言钉到真值容差
- 对抗性模拟审稿与全稿一致性审计作为投稿前硬门槛

## 适用场景

- 准备向 AER/AER:Insights/AEJ 投稿前自查识别策略与格式合规
- 在 agent 辅助下起草引言、正文与 R&R 回复信
- 构建符合 AEA 数据与代码可用性政策的复现包
- 投稿前跑一致性审计与模拟审稿抓问题

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  面向 《美国经济评论》（AER）、 AER: Insights 及 AEJ 系列期刊的 agent skill 栈。
> L18: 面向 *American Economic Review*（AER）、*AER: Insights* 以及 *AEJ* 系列期刊的 **agent skill 包**：覆盖**选题、文献定位、正文写作、识别策略、表图规范、投稿、模

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/AER-Skills 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-16", "2026-11-19", "2026-12-04", "2026-12-06"]
    y-axis "stars" 57 --> 64
    line [58, 62, 63, 62, 63, 63]
```

2026-11-06 58 → 2026-12-06 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0dc86036f040` · [字段定义](../../DATASET.md)*
