# lazarevtill/Morgan

⭐ 10 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lazarevtill/Morgan) · 个人维护

**自托管个人 agent 记忆内核：SQLite 本地优先存储，经 MCP/CLI 接入**

Morgan 为 AI 工具提供按项目隔离的记忆层：以单个 SQLite 数据库存来源记录，结合 sqlite-vec 与 FTS5 做语义与关键词检索，显式调用配置的聊天模型从证据推导带日期的事实，保留历史有效期区间；支持快照迁移恢复、不可变更正，通过 MCP 暴露七个工具或经 CLI 使用，项目归属取自所在 Git 仓库。需 Python 3.12+ 与兼容的聊天/嵌入端点，可选工作流仅限 macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 SQLite 数据库的本地优先记忆，语义（sqlite-vec）+关键词（FTS5）双路检索
- MCP 服务器暴露 remember/recall/facts/forget/ask_morgan/evidence/inspect_context 七个工具，四个只读
- 显式推导带有效期的事实并支持不可变更正链接
- 无模型服务器时可设 MORGAN_EMBEDDING_BACKEND=none 退化为词匹配

## 适用场景

- 给本地编码 agent 跨会话记住项目事实与出处
- 自托管场景下把个人记忆接入任意 MCP 客户端
- 需要证据可溯源（原始来源 ID 与修订状态）的记忆系统

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Project-scoped memory for AI tools, with a CLI and an MCP server.
> L81: Morgan exposes seven tools over stdio or streamable HTTP: `remember`, `recall`, `facts`,

## 星数曲线

```mermaid
xychart-beta
    title "lazarevtill/Morgan 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5a3c540ba34b` · [字段定义](../../DATASET.md)*
