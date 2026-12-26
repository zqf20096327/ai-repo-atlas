# tt-a1i/archify

⭐ 114,070 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**面向编码 Agent 的图表生成 Skill：将想法与代码库转为交互式图表**

以 Agent Skill 形式提供给 Claude Code、Codex、Cursor 等编码 Agent 使用，读取用户的想法描述、文档或代码仓库后生成经过验证的独立 HTML 交互图表，支持 10 种图表类型、离线 Shift+E 直接编辑、.excalidraw 与 .pptx 导出、8 语言架构诊断（依赖循环/耦合/热点）、PR 走查与 archify-action CI 漂移检查。也可作为浏览器内 Mermaid 转换工具零安装使用。Apache 2.0 许可，附微信/QQ 社群。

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

- 10 种图表类型与 8 种预设（含手绘风格）
- Architecture Diagnosis 支持 JS/TS、Python、Java、Kotlin、Go、Rust、C/C++ 仓库诊断
- Story 模式可录制 1080p/60fps 视频并导出可编辑 PPTX
- archify-action GitHub Action 提供 fail-on-drift CI 检查与 PR 评论

## 适用场景

- 让编码 Agent 阅读仓库生成带来源引用的架构图
- 诊断代码库的依赖循环、模块耦合与复杂度热点
- 在 PR/MR 上一键附加架构图并自动化漂移检查
- 生成带图表的单页解释性答案用于分享

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Interactive &amp; editable diagramming for AI agents — turn ideas, docs, or codebases into validated HTML visuals w
> L9:  Describe an idea, doc, or repository to Claude Code, Codex, Cursor, or Devin, and Archify generates a validated, st
> L140: **Architecture Diagnosis** reads a repository and shows how it actually hangs together: dependency cycles, tightly

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 99187 --> 115423
    line [100540, 100945, 101200, 101424, 101864, 102339, 102851, 103359, 103644, 104469, 105618, 107000, 107610, 108101, 109122, 109766, 110636, 111120, 111815, 112115, 112331, 112670, 113006, 113362, 113664, 113883, 114070]
```

2026-11-27 100,540 → 2026-12-26 114,070（+13,530）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c4c8e2a71a3` · [字段定义](../../DATASET.md)*
