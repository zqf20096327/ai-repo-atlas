# drobins25/craft

⭐ 87 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：规划、构建并测试功能，代码只读直到批准**

Craft 是一个 Claude Code 插件，把功能开发流程组织为故事（story）、周期（cycle）、mockup 与决策记录；通过 Write Gate 门控 Claude 的文件写入工具，代码库保持只读直到用户批准工作。提供 /craft:annotate 在浏览器中对运行中的页面打点批注并实时生效、/craft:mockup 生成三个候选页面、决策记忆与品味引擎把批准的设计固化为 design tokens，并支持 git worktree 并行构建。安装依赖 Claude Code 的 plugin marketplace 机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：Claude 文件写入工具被门控，批准前代码只读
- 浏览器内页面打点批注，改动实时落页且不写入源码
- 决策记忆与 Taste Engine：批准的样式固化为 design tokens 并自动应用到后续构建
- 基于 git worktree 的并行构建，各会话写门相互隔离

## 适用场景

- 在浏览器里指向运行中的页面，用批注让 AI 改 UI 而不碰代码
- 以周期方式批量规划功能，让插件逐个构建
- 并行开发多个功能分支而互不干扰
- 把已批准的设计决策沉淀为可复用的 design tokens

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L34: claude plugin marketplace add drobins25/craft
> L51: ### Write Gate

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-29"]
    y-axis "stars" 73 --> 88
    line [74, 81, 85, 86, 87, 87]
```

2026-11-30 74 → 2026-12-29 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `7f2829a590f0` · [字段定义](../../DATASET.md)*
