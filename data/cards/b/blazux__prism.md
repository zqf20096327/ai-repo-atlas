# blazux/prism

⭐ 13 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/blazux/prism) · 个人维护

**自托管 AI 助手：用本地或云端模型操作应用、写码并自建界面**

通过 Docker Compose 部署的自托管助手平台，运行在用户自己的硬件上，可接本地模型或多家 API。代理在沙箱工作区中执行代码、创建可复用 Python 工具、连接远程 MCP 服务器、按嵌入索引检索私有文档，并能构建持久化小组件钉到仪表盘；支持定时任务与 webhook 触发、个人/共享两种部署模式，另可连接 PrismVox 提供电话能力。默认栈附带 PostgreSQL、SearXNG 与 Traefik，需占用 48080/48082/80 端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理在沙箱工作区写代码、创建工具并自建界面小组件
- 支持连接远程 MCP 服务器扩展工具能力
- 文档按嵌入模型索引，提供私有知识库检索
- 定时任务、webhook 触发与 Telegram/Webex/Teams 通道

## 适用场景

- 把 CSV 变成可搜索、可编辑、可导出的持久化小应用
- 让助手连接邮箱、日历、笔记并代为执行日常工作
- 在共享模式下为团队提供个人与群组共用代理
- 通过电话线路让代理执行外呼任务并归档记录

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: **A self-hosted assistant that uses your apps, writes code, automates work and builds the missing interface.**
> L23: PRISM is built around a different premise: the agent has actual agency over its environment. It runs code in a sand
> L143: Use local models, Claude, OpenAI or compatible APIs, and switch between configured sources. Choose a sober theme f

## 星数曲线

```mermaid
xychart-beta
    title "blazux/prism 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a6e7b7162d93` · [字段定义](../../DATASET.md)*
