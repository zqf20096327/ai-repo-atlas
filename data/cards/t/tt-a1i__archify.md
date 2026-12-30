# tt-a1i/archify

⭐ 115,370 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**面向编码 Agent 的图表技能：把想法或代码库变成可交互图表**

一个安装到 Claude Code、Codex CLI、Cursor、OpenCode 等编码 Agent 的开源 Skill：用户用自然语言描述想法、文档或仓库，Agent 借助它生成经验证的独立交互式 HTML 图表，支持 10 种图表类型、离线 Shift+E 直接编辑、.excalidraw 与 .pptx 导出。还提供一页式问答页面（结论先行、带编号来源引用）、8 种语言的架构诊断（依赖环、耦合、复杂度热点）、PR 标注与 archify-action CI 漂移检查，以及 1080p 故事视频导出。浏览器端 Mermaid 编辑器可零安装试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 10 种图表类型 + 离线 Shift+E 直接编辑与 localStorage 草稿恢复
- Architecture Diagnosis 支持 JS/TS、Python、Java、Kotlin、Go、Rust、C/C++
- 一页式 Explainer：结论先行、来源引用固定到 commit、单文件 HTML 分享
- archify-pr Skill 与 archify-action GitHub Action 支持 PR 标注与 CI drift guard

## 适用场景

- 让 Agent 读取仓库生成带来源的架构图
- 排查 P99 延迟等问题时让 Agent 输出一页式解释页面
- 把 PR 变更标注到图表并导出讲解视频
- 用 CI 检测架构图与代码的漂移

## 场景标签

 · 领域:开发者工具/AI Agent 技能

## 证据(README 行号)

> L3:  Interactive &amp; editable diagramming for AI agents — turn ideas, docs, or codebases into validated HTML visuals w
> L9:  Describe an idea, doc, or repository to Claude Code, Codex, Cursor, or Devin, and Archify generates a validated, st
> L30:  Works with Claude Code, Codex, Cursor, OpenCode, and GitHub Copilot

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 100030 --> 116764
    line [101424, 101864, 102339, 102851, 103359, 103644, 104469, 105618, 107000, 107610, 108101, 109122, 109766, 110636, 111120, 111815, 112115, 112331, 112670, 113006, 113362, 113664, 113883, 114070, 114355, 114614, 115370]
```

2026-12-01 101,424 → 2026-12-30 115,370（+13,946）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `bd28ae3eb5d5` · [字段定义](../../DATASET.md)*
