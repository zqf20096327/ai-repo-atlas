# sh1nj1/collavre

⭐ 15 · Ruby · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/sh1nj1/collavre) · [官网](https://collavre.com) · 个人维护

**自托管的文档-任务-讨论- agent 上下文一体化工作区**

基于 Rails 8 的自托管协作工作区，将文档、任务、讨论与 AI agent 上下文合并为同一树形对象：块（block）同时是文档段落、任务与讨论线程，嵌套成树后子节点继承根节点固定的上下文规则。通过内置 MCP server 与 OpenAI 兼容 API 接入 agent，agent 沿树遍历获取带作用域的上下文。支持 Markdown 导入导出、GitHub/Slack 双向同步、块级实时聊天与层级权限。提供 Docker Compose 与源码两种部署方式，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 块同时承载文档/任务/讨论/agent 上下文四种角色，树形嵌套
- 上下文词法作用域继承：根节点固定的规则向下传递给所有子任务
- 内置 MCP server 与 OpenAI 兼容补全 API，agent 可遍历树
- Markdown 导入按标题深度生成任务树，进度自叶向根汇总

## 适用场景

- 让 AI agent 在执行任务时自动携带项目约定与部署规则
- 替代分开维护的文档、任务追踪与聊天记录
- 团队协作中把规格文档直接转成可跟进的任务树

## 场景标签

`知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L32: **One object, not three copies.** A *block* is simultaneously a document, a task, a
> L147: - An **MCP server** and an **OpenAI-compatible completion API**

## 星数曲线

```mermaid
xychart-beta
    title "sh1nj1/collavre 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-07 13 → 2026-12-24 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d2a2a2868f2f` · [字段定义](../../DATASET.md)*
