# eren23/attocode

⭐ 17 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/eren23/attocode) · 个人维护

**为 Codex/Claude Code/Cursor 等 MCP 客户端提供代码库理解的服务**

仓库现聚焦于独立产品 attocode-code-intel：一个可部署为本地 MCP 服务器或自托管服务的代码库智能引擎，为编码 agent 提供符号搜索、引用分析、依赖与影响分析、变更调查等工具；AST 导航与关键词搜索无需模型 API key，本地嵌入搜索、图分析与团队托管为可选增强。本地学习记录持久化于缓存数据库，可跨 agent 复用；远程部署依赖 PostgreSQL/Redis。原 Python agent 与教学课程已归档至 agent-archive-2026-10-16 标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器接入 Codex、Claude Code、Cursor 等客户端，init 命令自动配置
- AST 导航与关键词搜索无需模型 API key；嵌入搜索与图分析为可选增强
- 变更调查工作流结合 Git diff、调用者证据、import 影响与候选测试，可导出 JSON/Markdown
- 自托管团队模式提供 PostgreSQL 知识共享、权限校验与跨仓库搜索

## 适用场景

- 让编码 agent 在动手改代码前先通过 bootstrap 获取相关代码与结构
- 团队共享代码库分析与学习记录，供多个 agent 复用
- 调查一次变更的影响面并生成候选测试清单

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Codebase understanding for **Codex, Claude Code, Cursor, and other MCP clients**. Run it on your working tree, or co
> L5: The intelligence engine now lives in `packages/code-intel` and ships as **`attocode-code-intel`**, independently of 

## 星数曲线

```mermaid
xychart-beta
    title "eren23/attocode 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1f794baecd6d` · [字段定义](../../DATASET.md)*
