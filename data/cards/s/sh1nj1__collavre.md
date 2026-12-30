# sh1nj1/collavre

⭐ 15 · Ruby · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/sh1nj1/collavre) · [官网](https://collavre.com) · 个人维护

**自托管的文档/任务/讨论/Agent 上下文一体化工作区**

基于 Rails 8 的自托管协作工作区，核心机制是把文档、任务、讨论与 agent 上下文合并为一个可嵌套成树的 block 对象：标题深度一对一映射树深度，导入 Markdown 即生成任务树，进度自叶向根汇总；在任意节点固定的上下文块会被所有后代继承，agent 经 MCP 服务器检索并遍历树时直接获得该作用域。内置块级实时聊天、层级权限、GitHub/Slack 双向同步、WebAuthn/OAuth 认证，以及 OpenAI 兼容补全 API。提供 Docker Compose、Railway 与源码三种运行方式，AGPL-3.0 许可。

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

- block 同时是文档、任务、讨论与 agent 上下文单元，嵌套成树
- 上下文词法作用域：根节点固定规则，后代任务自动继承
- 提供 MCP 服务器与 OpenAI 兼容补全 API，agent 经 MCP 遍历树
- Markdown 导入导出、块级实时聊天、GitHub/Slack 双向同步

## 适用场景

- 自托管管理团队文档、任务与讨论，替代在多份副本间手动同步
- 让 AI agent 经 MCP 读取带层级上下文的任务树
- 把 Markdown 规格文档导入为可跟踪进度的任务树

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One living tree for docs, tasks, discussions, and AI agent context.**
> L32: **One object, not three copies.** A *block* is simultaneously a document, a task, a
> L41: traverse the rest of the tree itself over MCP.

## 星数曲线

```mermaid
xychart-beta
    title "sh1nj1/collavre 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-22", "2026-12-30"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-07 13 → 2026-12-30 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b1c3743c9b5d` · [字段定义](../../DATASET.md)*
