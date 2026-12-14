# tt-a1i/archify

⭐ 109,122 · JavaScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**把想法、计划或代码库变成可交互图表的 Agent Skill**

Archify 是一个面向 AI 编码代理（Claude Code、Codex、Cursor、OpenCode、GitHub Copilot）的 Agent Skill：用户向代理描述想法或让它读取仓库，生成 10 种类型的可交互 HTML 图表、4 种风格的单页解答（Explainer）、架构诊断（依赖环、耦合模块、复杂度热点、层级违规，支持 JS/TS、Python、Java、Go、Rust、C/C++）以及 1080p 故事视频与 PR/MR 走查。输出为自包含 HTML，查看无需安装 Archify。官网之外存在第三方付费服务，与本项目本身无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 22,84 位贡献者
- 涨星:近 1 天 **+571**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 10 种图表类型与单页 Explainer（结论先行、来源编号引用、可导出长图/PDF）
- Architecture Diagnosis 读取仓库生成依赖环、耦合与热点分析，支持 6 种语言
- Story 视频导出（1080p/60fps，WebM 或 MP4）与 PR/MR 图表走查（archify-pr Skill）
- 输出为自包含离线 HTML，可通过代理继续对话式修改

## 适用场景

- 让代理读取仓库生成有来源依据的架构图
- 排查 API 延迟等问题时生成一页式解答报告
- 为 PR 或分支生成图表化的变更走查并附到 GitHub/GitLab
- 把旅行计划、学习路线等想法变成可交互页面

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  Start with an idea, a question, or a plan. Describe it to your AI agent, and Archify turns it into an interactive H
> L141: **Architecture Diagnosis** reads a repository and shows how it actually hangs together: dependency cycles, tightly
> L154: - **PR walkthrough.** Ask your agent to explain a pull request or branch: Archify marks what changed directly on t

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 95487 --> 110361
    line [96726, 97158, 97463, 97722, 98025, 98299, 98560, 98767, 99124, 99898, 100540, 100945, 101200, 101424, 101864, 102339, 102851, 103359, 103644, 104469, 105618, 107000, 107610, 108101, 109122]
```

2026-11-15 96,726 → 2026-12-14 109,122（+12,396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `43d9b211e5cb` · [字段定义](../../DATASET.md)*
