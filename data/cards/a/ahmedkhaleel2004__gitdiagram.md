# ahmedkhaleel2004/gitdiagram

⭐ 20,652 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ahmedkhaleel2004/gitdiagram) · [官网](https://gitdiagram.com) · 个人维护

**把 GitHub 仓库转成交互式架构图与讲解视频的开发者工具**

将公开或私有 GitHub 仓库转换为交互式架构图：读取源文件（上限 8 MB）分析文件间引用，结合 README 由 AI 模型生成组件划分与说明，再校验连线与路径后输出 Mermaid 流程图，生成约 10 秒并缓存。支持点击组件跳转代码、导出 PNG/Mermaid、嵌入 README，并可生成约一分钟的解说视频（制作处于 early access）。免费层有每日限额，可改用自有 OpenAI API key。同时以远程 MCP 服务器形式供 AI agent 调用。仅支持 GitHub 源，非完整依赖图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 4.3 天,年发版 0,5 位贡献者
- 涨星:近 1 天 **+47**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- 一键将 GitHub 仓库转为可点击跳转代码的 Mermaid 架构图
- 远程 MCP 服务器（gitdiagram.com/mcp）供 Claude Code、Cursor 等 agent 读取架构信息
- 生成约一分钟解说视频，支持 MP4 横竖版下载
- 生成后校验连线与文件路径，图与 Mermaid 源可导出

## 适用场景

- 接手新项目时快速了解代码库整体结构
- 给开源项目贡献前先看架构图定位模块
- 在 README 中嵌入自动生成的架构图
- 让编码 agent 通过 MCP 获取仓库结构地图

## 场景标签

 · 领域:开发者工具/代码可视化

## 证据(README 行号)

> L36: GitDiagram reads the repository's source files (up to 8 MB of them, the ones most worth reading first) and works ou
> L60: GitDiagram is a remote MCP server at `https://gitdiagram.com/mcp` (no key or sign-in). Agents can read a public rep

## 星数曲线

```mermaid
xychart-beta
    title "ahmedkhaleel2004/gitdiagram 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18985 --> 20803
    line [19136, 19147, 19153, 19159, 19180, 19195, 19207, 19221, 19224, 19237, 19267, 19592, 19756, 19854, 19923, 19992, 20087, 20141, 20240, 20293, 20340, 20387, 20443, 20494, 20540, 20599, 20652]
```

2026-11-27 19,136 → 2026-12-26 20,652（+1,516）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `080ab9cf8ec3` · [字段定义](../../DATASET.md)*
