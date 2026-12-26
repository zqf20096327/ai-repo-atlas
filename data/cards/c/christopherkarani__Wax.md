# christopherkarani/Wax

⭐ 818 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/christopherkarani/Wax) · 个人维护

**为 AI agent 提供单文件本地共享记忆层**

Wax 将 agent 的长期记忆存入单个本地 .wax 文件，内含文档、FTS5 全文检索、CoreML 向量与 WAL；通过 MCP 服务器让 Claude Code、Codex、Cursor、Hermes 等多个宿主读写同一份记忆，多客户端共享一个本地 HTTP broker。remember 不调用 LLM 抽取事实，检索采用混合（文本+向量）方式；内置 e5 端侧嵌入器，支持 Apple Foundation Models 的 Swift 工具集成与 PhotoMemory/VideoMemory 实验特性。安装依赖 npm，Swift 应用通过 SwiftPM 引入。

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

- 单文件存储：文档、FTS5 检索、CoreML 向量与 WAL 位于同一 .wax 文件
- 多 agent 宿主共享同一记忆，通过 MCP（stdio 或本地 HTTP）接入
- remember 不调用 LLM 抽取事实，混合检索在毫秒级返回
- 提供 Foundation Models 集成与 WaxUI MemoryScreen 供用户查看/修改记忆

## 适用场景

- 让 Claude Code、Cursor 等多个编码 agent 跨会话保留并共享记忆
- 为 Apple 端侧模型应用添加持久化长期记忆
- 在本地保存照片/视频的 OCR 与关键帧记忆（实验特性）
- 团队多个 bot 统一接入同一记忆服务器并执行记忆策略

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: That stages the MCP server, the on-device embedders (e5 for new stores), and operator skill on Apple Silicon. Wire 
> L32: Cursor ──────┼─ MCP ─→  one HTTP writer  ─→  ~/.wax/memory.wax

## 星数曲线

```mermaid
xychart-beta
    title "christopherkarani/Wax 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26"]
    y-axis "stars" 812 --> 819
    line [816, 815, 813, 814, 815, 817, 818, 818]
```

2026-11-27 816 → 2026-12-26 818（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `51f29cf33041` · [字段定义](../../DATASET.md)*
