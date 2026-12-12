# ahmedkhaleel2004/gitdiagram

⭐ 19,756 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ahmedkhaleel2004/gitdiagram) · [官网](https://gitdiagram.com) · 个人维护

**把任意 GitHub 仓库变成可交互架构图与一分钟讲解视频**

面向开发者的代码库可视化工具：将公开或私有 GitHub 仓库转换为 AI 生成的交互式架构图，附流式讲解，点击组件可跳转到对应文件，支持导出 PNG 或复制 Mermaid 源码；新增功能可将仓库生成为约一分钟的解说视频（横屏/竖屏 MP4，内嵌字幕），视频生成处于早期访问阶段。同时提供远程 MCP 服务器（无需密钥），供 AI agent 读取架构说明、组件与连接关系。本地运行需 Bun、Cloudflare R2、Upstash Redis 及 OpenAI 或 OpenRouter API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 4.3 天,年发版 0,5 位贡献者
- 涨星:近 1 天 **+47**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- 仓库 URL 将 hub 替换为 diagram 即可生成架构图
- 点击图组件跳转到对应文件或目录
- 远程 MCP 服务器供 AI agent 读取图表与 Mermaid 源码
- 支持生成一分钟解说视频（早期访问）

## 适用场景

- 快速了解陌生开源仓库的整体架构
- 为私有仓库生成架构图做团队讲解
- 让 AI agent 通过 MCP 读取代码库结构信息
- 为项目生成一分钟介绍视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Visualize any codebase: turn any public or private GitHub repository into an interactive architecture diagram, or wa
> L27: - **Explore the architecture** with an AI-generated diagram and streamed explanation.
> L34: GitDiagram is a remote MCP server at `https://gitdiagram.com/mcp` (no key or sign-in). Agents can read a public rep

## 星数曲线

```mermaid
xychart-beta
    title "ahmedkhaleel2004/gitdiagram 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 18826 --> 19840
    line [18910, 18927, 18939, 18961, 18975, 18990, 19012, 19036, 19063, 19078, 19095, 19113, 19136, 19147, 19153, 19159, 19180, 19195, 19207, 19221, 19224, 19237, 19267, 19592, 19756]
```

2026-11-13 18,910 → 2026-12-12 19,756（+846）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1ba1e3b1508a` · [字段定义](../../DATASET.md)*
