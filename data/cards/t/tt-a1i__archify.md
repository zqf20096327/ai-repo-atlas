# tt-a1i/archify

⭐ 103,644 · JavaScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**AI 编码代理的图表技能：把想法/代码库生成交互式图表**

一个面向 Claude Code、Codex、Cursor 等 AI 编码代理的 Agent Skill：用户向代理描述想法或让其读取仓库，Archify 生成可交互探索的独立 HTML 输出。功能包括 10 种图表类型、4 种风格的单页解答（Explainer）、架构诊断（依赖环、耦合模块、复杂度热点，支持 JS/TS、Python、Java、Go、Rust、C/C++）、1080p 故事视频导出与 PR/MR 讲解。输出为自包含 HTML，查看无需安装 Archify。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 10 种图表类型与 4 种风格的单页解答输出为独立 HTML
- 架构诊断：依赖循环、耦合模块、复杂度热点，支持 JS/TS、Python、Java、Go、Rust、C/C++
- 故事模式可导出 1080p 60fps 视频（WebM/MP4）
- PR/MR 讲解：在图上标记变更并附到 GitHub PR 或 GitLab MR

## 适用场景

- 让 AI 代理读取仓库生成带来源的架构图
- 分析模块耦合、依赖环与复杂度热点并生成修复任务
- 把 Pull Request 变更讲解附到代码评审中
- 把旅行计划、学习地图等想法做成可分享的交互页面

## 场景标签

 · 领域:开发者工具/AI 代理技能

## 证据(README 行号)

> L7:  Official channels： archify.si · GitHub Archify is free and open source. Third-party online services and paid plans 
> L28:  Works with Claude Code, Codex, Cursor, OpenCode, and GitHub Copilot
> L144: **Architecture Diagnosis** reads a repository and shows how it actually hangs together: dependency cycles, tightly

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 87140 --> 105144
    line [88640, 94683, 95353, 95610, 95890, 96197, 96419, 96726, 97158, 97463, 97722, 98025, 98299, 98560, 98767, 99124, 99898, 100540, 100945, 101200, 101424, 101864, 102339, 102851, 103359, 103644]
```

2026-11-06 88,640 → 2026-12-06 103,644（+15,004）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `19237eeaea82` · [字段定义](../../DATASET.md)*
