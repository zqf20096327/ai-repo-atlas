# christopherkarani/Wax

⭐ 813 · Swift · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/christopherkarani/Wax) · 个人维护

**给 AI agent 提供共享本地记忆层的单文件存储与 MCP 服务**

以单个 .wax 文件为存储单元的本地优先记忆层：文件内含文档、FTS5 文本检索、CoreML 向量与 WAL，供 Claude Code、Codex、Cursor、Hermes 等多个 MCP 宿主读写同一份记忆，多客户端通过本地 HTTP broker（127.0.0.1:3000）共享。提供 npm 安装的 MCP 服务器、Swift SDK 及 iOS/macOS 应用集成，支持 e5/MiniLM 端侧嵌入混合检索，remember 写入不调用 LLM。运行目标平台为 Apple Silicon；Foundation Models 集成需系统模型可用。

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

- 单 .wax 文件内含文档、FTS5 检索、CoreML 向量与 WAL
- MCP 服务器接入多个宿主（Claude Code/Codex/Cursor/Hermes 等）共享同一记忆
- remember 写入不调用 LLM 提取事实，混合检索读取
- 提供 Swift SDK 与 Apple Foundation Models（waxRemember/waxRecall/waxSearch 工具）集成

## 适用场景

- 让多个 agent 客户端跨会话共享与检索同一份记忆
- 在 iOS/macOS 应用内给 Apple 端侧模型加长期记忆
- 替代手动维护 MEMORY.md 类宿主便签文件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L2:  Wax — local-first shared memory for AI agents
> L27: Wax is a **shared memory file** for agents and on-device models.
> L36: The store is one file. Documents, FTS5 text search, CoreML vectors, and a WAL live inside it. iCloud or AirDrop the

## 星数曲线

```mermaid
xychart-beta
    title "christopherkarani/Wax 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-12-05", "2026-12-12", "2026-12-13"]
    y-axis "stars" 808 --> 817
    line [809, 810, 811, 810, 811, 815, 816, 815, 813, 813]
```

2026-11-14 809 → 2026-12-13 813（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8046b15856f1` · [字段定义](../../DATASET.md)*
