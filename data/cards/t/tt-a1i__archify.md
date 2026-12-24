# tt-a1i/archify

⭐ 113,664 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**把想法/文档/代码库变成可交互图表的 Agent Skill**

Archify 是面向 AI 编码代理的技能（Skill）：向 Claude Code、Codex、Cursor 等代理描述想法、文档或仓库后，生成经校验、可离线浏览和分享的独立交互式 HTML 图表，覆盖 10 种图类型，并支持一页式问答页面（Explainer）、8 语言架构诊断（依赖环、耦合模块、复杂度热点、分层违规）、Story 视频导出与 PR 走查（archify-action 做 CI 漂移检查）。输出为自包含 HTML，查看无需安装 Archify；项目本体以 Apache 2.0 开源，第三方在线服务由外部运营方提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 22,84 位贡献者
- 涨星:近 1 天 **+571**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 10 种图表类型，输出独立交互式 HTML，查看端无需安装
- 架构诊断支持 JS/TS、Python、Java、Kotlin、Go、Rust、C/C++ 共 8 种语言
- archify-action GitHub Action 提供 CI 漂移检查与 PR 图表评论
- Story 模式可导出 1080p/60fps 视频与可编辑 .pptx，另支持 .excalidraw 导出

## 适用场景

- 让代理读取仓库生成带源码引用的架构图
- 诊断模块耦合、依赖环与复杂度热点并把修复任务交回代理
- 为 PR/MR 生成变更标注图表并纳入 CI 检查
- 把问题答案整理成一页式图文说明并导出分享

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Interactive diagramming for AI agents — turn ideas, docs, or codebases into validated HTML visuals.
> L9:  Describe an idea, doc, or repository to Claude Code, Codex, Cursor, or Devin, and Archify generates a validated, st
> L28:  Works with Claude Code, Codex, Cursor, OpenCode, and GitHub Copilot

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 97670 --> 115118
    line [99124, 99898, 100540, 100945, 101200, 101424, 101864, 102339, 102851, 103359, 103644, 104469, 105618, 107000, 107610, 108101, 109122, 109766, 110636, 111120, 111815, 112115, 112331, 112670, 113006, 113362, 113664]
```

2026-11-25 99,124 → 2026-12-24 113,664（+14,540）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2907edf814f8` · [字段定义](../../DATASET.md)*
