# MystenLabs/walrus-memory

⭐ 140 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/MystenLabs/walrus-memory) · [官网](https://walrus.xyz/memory) · 组织维护

**跨应用与会话的 AI agent 便携记忆层**

由 Mysten Labs 提供的 agent 记忆层：为 AI agent 提供跨应用、跨会话的持久化记忆存储。流程为 scope→store→recall→restore，由 relayer 负责嵌入、加密、上传 Walrus、基于 pgvector 的检索与索引重建；记忆加密存于 Walrus，元数据存 PostgreSQL，Redis 用于重放保护与限流。以 TypeScript SDK（pnpm/npm 安装）提供三种导出入口，含 Vercel AI SDK 中间件集成与 OpenClaw agent 记忆插件；架构含 Rust relayer、Node.js sidecar、Sui indexer 与 React dashboard。当前处于 beta 阶段，本地开发需 Node.js 22 并先构建 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- relayer 处理嵌入、加密、Walrus 上传下载、检索与恢复的全流程
- 手动客户端模式：用户自管嵌入调用与本地 SEAL 操作
- Vercel AI SDK 中间件集成（streamText/generateText 等）
- OpenClaw 插件提供自动 recall 与 capture 钩子

## 适用场景

- 为跨应用使用的 agent 提供持久化长期记忆
- 多 agent 系统间共享可验证的记忆数据
- 通过 OpenClaw 插件为 agent 添加自动记忆能力

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Walrus Memory enables AI agents to operate reliably across apps and sessions,
> L84: |`@mysten-incubation/memwal`|Default client (`MemWal`). The relayer handles embedding, encryption, Walrus upload/do
> L109: Walrus Memory has a Rust relayer with a Node.js sidecar for Seal and Walrus,

## 星数曲线

```mermaid
xychart-beta
    title "MystenLabs/walrus-memory 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-05"]
    y-axis "stars" 124 --> 141
    line [131, 125, 133, 134, 135, 137, 136, 137, 138, 139, 140, 140]
```

2026-11-02 131 → 2026-12-05 140（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d80fd8260724` · [字段定义](../../DATASET.md)*
