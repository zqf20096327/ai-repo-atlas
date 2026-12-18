# tt-a1i/archify

⭐ 111,815 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**把想法、计划或代码库转成交互式图表与单页解答的 Agent Skill**

以 Agent Skill 形式分发的工具：用户向 AI agent 描述想法、问题或让它读取仓库，生成可交互的自包含 HTML——覆盖 10 种图表类型、4 种风格的单页 Explainer 解答、架构诊断（依赖环、耦合模块、复杂度热点、分层规则违例）与 1080p 故事视频、PR/MR 讲解。架构诊断支持 JS/TS、Python、Java、Go、Rust、C/C++。输出为独立 HTML 文件，浏览器直接打开即可交互；第三方付费服务由其他运营商提供，与 Archify 本体无关。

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

- 10 种图表类型与 4 种风格的单页 Explainer，结论先行、面板可分步修订
- Architecture Diagnosis 读仓库输出依赖环、耦合、热点与分层违例，附修复任务
- PR/MR walkthrough 在图表上标注变更并可附到 GitHub PR/GitLab MR
- 输出自包含 HTML，查看端无需安装 Archify

## 适用场景

- 让 agent 读取代码库生成带出处的架构图与诊断报告
- 向 agent 提问复杂问题并获得单页图文解答与 P99 排查说明
- 把 PR 变更可视化并附到代码评审中
- 将行程、学习地图等计划生成为可分享的交互页面

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  Start with an idea, a question, or a plan. Describe it to your AI agent, and Archify turns it into an interactive H
> L28:  Works with Claude Code, Codex, Cursor, OpenCode, and GitHub Copilot
> L136: **Architecture Diagnosis** reads a repository and shows how it actually hangs together: dependency cycles, tightly

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 96313 --> 113224
    line [97722, 98025, 98299, 98560, 98767, 99124, 99898, 100540, 100945, 101200, 101424, 101864, 102339, 102851, 103359, 103644, 104469, 105618, 107000, 107610, 108101, 109122, 109766, 110636, 111120, 111815]
```

2026-11-19 97,722 → 2026-12-18 111,815（+14,093）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `1c10cb97096f` · [字段定义](../../DATASET.md)*
