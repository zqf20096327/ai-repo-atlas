# EugenesDad/RisuAI-Agent-plugin

⭐ 22 · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/EugenesDad/RisuAI-Agent-plugin) · 个人维护 · 中文 README

**为 RisuAI 提供上下文组织与长期记忆管理的插件**

运行于 RisuAI 之上的插件，组织角色卡、聊天与模块数据，在每轮请求前检索相关条目注入提示，并在模型响应后记录 Objects/Events/Relationships/Knowledge 四类剧情进展，支持记录整合、长期摘要、从历史聊天重建记录与续写聊天。检索可用 Decision Model、Embedding Model 或关键词匹配回退；需自行调整预设提示布局（提供本地 Python 预设调整工具）；使用 RisuAI 插件存储，无需外部数据库；额外模型请求会增加用量与延迟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类剧情记录（Objects/Events/Relationships/Knowledge）与记录整合机制
- Decision Model + Embedding Model 检索，均可关闭并回退关键词匹配
- 从既有聊天历史重建 Play Records，被裁剪对话可用 Lorebook 摘要恢复
- 本地 Python 工具将用户自有 .risup 预设适配到 V6 提示布局

## 适用场景

- 长对话角色扮演中维持长期记忆与剧情一致性
- 过滤无关条目以减少每轮请求的 token 占用
- 在既有长聊天中途启用记忆管理并重建记录

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L5: RisuAI Agent V6 is a context and memory management plugin for RisuAI. It organizes character-card, chat, and module 
> L12: > V6 makes additional model requests. For more relevant retrieval, configure a **Decision Model**, an **Embedding M
> L27: - **Flexible retrieval:** Uses a Decision Model, an Embedding Model, or both to select relevant entries. If both ar

## 星数曲线

```mermaid
xychart-beta
    title "EugenesDad/RisuAI-Agent-plugin 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-12-02 19 → 2026-12-31 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `26c70aa25b6c` · [字段定义](../../DATASET.md)*
