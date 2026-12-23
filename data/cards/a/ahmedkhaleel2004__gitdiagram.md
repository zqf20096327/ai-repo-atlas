# ahmedkhaleel2004/gitdiagram

⭐ 20,494 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ahmedkhaleel2004/gitdiagram) · [官网](https://gitdiagram.com) · 个人维护

**给开发者把 GitHub 仓库转成交互式架构图与讲解视频**

将任意公开或私有 GitHub 仓库转换为可交互的架构图，并支持生成约一分钟的解说视频；点击图中组件可跳转到对应文件或目录，图可导出为 PNG 或 Mermaid 源码。私有仓库通过 GitHub token 访问。同时提供远程 MCP 服务器（无需密钥登录），供 AI agent 读取仓库架构说明、组件、连接与 Mermaid 源码，并可检索已存储的图表。本地运行需 Bun、Cloudflare R2、Redis 兼容 HTTP 端点及 OpenAI 或 OpenRouter API key。视频生成默认关闭，需额外配置并处于 early access。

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

- 仓库 URL 中将 hub 替换为 diagram 即可生成架构图
- 远程 MCP 服务器供 AI agent 读取与检索图表
- 导出 PNG 或复制 Mermaid 源码，组件可跳转源码文件
- 生成约一分钟的解说视频（MP4，横屏/竖屏，含字幕）

## 适用场景

- 快速了解不熟悉的开源仓库的整体结构
- 向团队讲解项目架构并导出图表
- 让 AI agent 通过 MCP 查询仓库架构信息

## 场景标签

 · 领域:开发者工具/代码可视化

## 证据(README 行号)

> L3: Visualize any codebase: turn any public or private GitHub repository into an interactive architecture diagram, or wa
> L34: GitDiagram is a remote MCP server at `https://gitdiagram.com/mcp` (no key or sign-in). Agents can read a public rep

## 星数曲线

```mermaid
xychart-beta
    title "ahmedkhaleel2004/gitdiagram 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18937 --> 20635
    line [19078, 19095, 19113, 19136, 19147, 19153, 19159, 19180, 19195, 19207, 19221, 19224, 19237, 19267, 19592, 19756, 19854, 19923, 19992, 20087, 20141, 20240, 20293, 20340, 20387, 20443, 20494]
```

2026-11-24 19,078 → 2026-12-23 20,494（+1,416）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f1937774c254` · [字段定义](../../DATASET.md)*
