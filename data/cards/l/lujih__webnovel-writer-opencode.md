# lujih/webnovel-writer-opencode

⭐ 235 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/lujih/webnovel-writer-opencode) · [官网](https://wnw.cszxorx.dpdns.org) · 个人维护 · 中文 README

**网文作者的 OpenCode 长篇连载 AI 写作系统**

面向长篇中文网文创作的 OpenCode 插件系统，改编自 lingfengQAQ/webnovel-writer。通过三层 RAG 上下文、故事合约引擎、SSOT 事件溯源与 Graph-RAG 实体图谱应对连载中的遗忘与幻觉问题；含 6 维度审查管线、三层记忆压缩、一致性错误密度指标、叙事预报与番茄/七猫发布适配。需 Node.js ≥22、Python 3.10+ 与 OpenCode 2.x，仅支持 V2，V1 不再兼容。GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 RAG + SSOT 事件溯源维持长篇一致性，支持 200 万字量级连载
- 6 维度审查管线与 Code Checker 硬约束拒章
- 叙事预报生成 2-5 个候选未来分支，确定性模板不依赖 LLM
- Playwright 自动化发布番茄/七猫平台

## 适用场景

- 在 OpenCode 中连载百万字级网文并保持设定一致
- 批量写作后按维度审查与修复章节
- 一键发布章节到番茄/七猫平台

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L52: Webnovel Writer for OpenCode 是一个面向长篇中文网文的 AI 辅助写作系统。它通过分层 RAG 检索、故事合约引擎和结构化质量审查，解决 AI 在连载创作中的"遗忘"和"幻觉"问题，支持从项目初始化到平
> L63: **系统要求**：Node.js ≥ 22、Python 3.10+、**OpenCode 2.x**（本项目已放弃 V1 兼容，V1 请用 v3.1.x 及更早版本）。

## 星数曲线

```mermaid
xychart-beta
    title "lujih/webnovel-writer-opencode 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-28", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 226 --> 237
    line [227, 228, 229, 230, 231, 232, 233, 234, 236, 235, 235]
```

2026-11-22 227 → 2026-12-29 235（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `57254bdc83f2` · [字段定义](../../DATASET.md)*
