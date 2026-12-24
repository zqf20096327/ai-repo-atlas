# christopherkarani/Wax

⭐ 818 · Swift · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/christopherkarani/Wax) · 个人维护

**给 AI agent 提供共享本地记忆文件的 MCP 记忆层**

Wax 是一个本地优先的共享记忆层：把多个 agent 宿主（Claude Code、Codex、Cursor、Hermes 等）的记忆存进单个 .wax 文件，内含文档、FTS5 文本检索、CoreML 向量与 WAL。通过 MCP 服务器以 remember/recall 等工具供宿主读写同一份记忆，多个客户端可共享 127.0.0.1:3000 的 HTTP 服务器；remember 不调用 LLM 抽取事实。另提供 Swift SDK，可集成到 iOS/macOS 应用及 Apple Foundation Models 会话。限制：本地嵌入器在 Apple Silicon 上运行，Foundation Models 模式需要 Apple Intelligence。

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

- 多个 agent 宿主读写同一份 .wax 记忆文件，经 MCP 共享
- 混合检索：FTS5 文本搜索 + CoreML 设备端向量（e5 嵌入器）
- remember 不调用 LLM 抽取事实，直接存储原句
- Swift SDK 支持 Apple Foundation Models 与 PhotoMemory/VideoMemory 实验性门面

## 适用场景

- 让 Claude Code 与 Cursor 等多个宿主共享跨会话记忆
- 为 iOS/macOS 应用内的设备端模型添加持久记忆
- 团队多个 agent bot 统一接入同一记忆存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L2:  Wax — local-first shared memory for AI agents
> L27: Wax is a **shared memory file** for agents and on-device models.
> L32: Cursor ──────┼─ MCP ─→  one HTTP writer  ─→  ~/.wax/memory.wax

## 星数曲线

```mermaid
xychart-beta
    title "christopherkarani/Wax 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 812 --> 819
    line [816, 815, 813, 814, 815, 817, 818, 818]
```

2026-11-25 816 → 2026-12-24 818（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8c8829aad4dc` · [字段定义](../../DATASET.md)*
