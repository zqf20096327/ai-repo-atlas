# christopherkarani/Wax

⭐ 818 · Swift · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/christopherkarani/Wax) · 个人维护

**给 AI agent 提供跨会话共享本地记忆的 MCP 记忆层**

Wax 以单个本地 .wax 文件为多个 agent（Claude Code、Codex、Cursor、Hermes 等）提供持久共享记忆：文件内含文档、FTS5 文本检索与 CoreML 向量，通过 MCP server（stdio 或本机 HTTP）供各 host 读写同一份记忆，跨会话留存。remember 不调用 LLM 抽取事实，检索为混合搜索；嵌入器在设备端运行（新库默认 e5-small-v2）。另提供 Swift SDK 供 iOS/macOS 应用内直接集成，并对接 Apple Foundation Models 的 LanguageModelSession 注册记忆工具。限制：依赖 Apple Silicon 与 Apple Intelligence 的 Foundation Models 场景需系统支持；实验性 PhotoMemory/VideoMemory 支持照片与视频。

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

- 单文件存储：文档、FTS5 文本检索、CoreML 向量与 WAL 同在一个 .wax 文件
- MCP server 供多个 host 共享同一份记忆，stdio 或 127.0.0.1 HTTP
- remember 不调用 LLM，混合检索在本机完成
- Swift SDK 与 Apple Foundation Models 集成，注册 waxRemember/waxRecall/waxSearch 工具

## 适用场景

- 让 Claude Code、Codex、Cursor 等多个 agent 跨会话共享同一份记忆
- 为 iOS/macOS 应用内集成的模型添加本地长期记忆
- 在本机离线保存照片/视频相关的记忆（OCR、关键帧）

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L2:  Wax — local-first shared memory for AI agents
> L27: Wax is a **shared memory file** for agents and on-device models.
> L36: The store is one file. Documents, FTS5 text search, CoreML vectors, and a WAL live inside it. iCloud or AirDrop the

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `98d3a5a73e28` · [字段定义](../../DATASET.md)*
