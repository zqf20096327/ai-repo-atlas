# talirezun/the-curator

⭐ 108 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/talirezun/the-curator) · 个人维护

**把文档沉淀为可拥有的 markdown 知识库并供 agent 跨会话读取**

本地应用，将用户放入的 PDF、Markdown、文本等阅读材料整理为相互链接的 markdown wiki，新来源更新既有页面而非复制；wiki 可在 Obsidian 中阅读，通过用户自己的 GitHub 私有仓库同步，支持团队共建（Shared Brain）。同时以 MCP 桥与 my-curator 命令行为 agent 提供项目工作状态与基础文档，使工作跨会话、模型、机器延续。依赖 AI 公司 API key，Windows/Mac 提供安装包，Linux 以本地服务器运行于浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 新来源增量更新既有 wiki 页面，形成跨链接知识图
- 三类上下文分层管理：积累型知识、可覆盖的工作状态、逐字保留的基础文档
- 经 MCP 或 my-curator 命令行为 agent 提供会话启动上下文与保存交接
- 数据为本地明文 markdown，存于用户自有 GitHub 仓库

## 适用场景

- 把长期阅读的文章与笔记沉淀成个人 wiki
- 团队或课题组共建共享知识库
- 让编码 agent 在新会话中恢复上次工作进度
- 更换模型或工具时保留积累的项目上下文

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L74: The building half is what you touch first. You drop in the things you read — PDFs, Markdown and
> L108: before it can start — the state and the canonical documents — arrive in a single MCP call.
> L118: |work across sessions with agent harnesses|a **project**: foundations → working state → agents over MCP or the `my

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-05"]
    y-axis "stars" 99 --> 109
    line [102, 100, 103, 104, 105, 107, 108, 108]
```

2026-11-02 102 → 2026-12-05 108（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `6b48f68fb4c0` · [字段定义](../../DATASET.md)*
