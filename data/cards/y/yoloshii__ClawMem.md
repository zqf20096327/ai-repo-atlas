# yoloshii/ClawMem

⭐ 215 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yoloshii/ClawMem) · 个人维护

**给 AI Agent 提供本地记忆层的工具：混合检索的持久化记忆**

ClawMem 是运行在本地的 Agent 记忆层，将 markdown 笔记、项目文档与会话记录写入本地 SQLite 库，提供 BM25+向量+重排序的混合检索、意图分类、语义/时间/因果多图遍历与自我演化的记忆条目。通过 Claude Code hooks、MCP server、OpenClaw 插件或 Hermes MemoryProvider 接入，多种接入路径共享同一记忆库。本地 GGUF 模型做会话观察提取，无 API key、无云依赖；Windows 原生不推荐，建议 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25+向量+RRF融合+交叉编码器重排序的混合检索
- 通过 hooks/MCP server/OpenClaw/Hermes 插件四种方式接入，共享同一本地 SQLite 记忆库
- 本地 GGUF 观察模型提取决策/偏好/里程碑，全程无 API key、无云依赖
- 支持时间线导航、pin/snooze 生命周期与策略驱动归档

## 适用场景

- 让 Claude Code 会话自动获得相关历史上下文
- 多个 Agent（Claude Code/OpenClaw/Hermes）之间共享项目记忆
- 导入 ChatGPT/Claude.ai/Slack 对话记录建立可检索知识库
- 跨会话生成 handoff 文档接续工作

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **On-device memory for Claude Code, OpenClaw, Hermes, and AI agents.** Retrieval-augmented search, hooks, and an MCP
> L9: Integrates via Claude Code hooks, an MCP server (works with any MCP-compatible client), a native OpenClaw plugin, or
> L52: Runs fully local with no API keys and no cloud services. Integrates via Claude Code hooks and MCP tools, as a nativ

## 星数曲线

```mermaid
xychart-beta
    title "yoloshii/ClawMem 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-13", "2026-12-15", "2026-12-25"]
    y-axis "stars" 211 --> 216
    line [212, 214, 215, 215]
```

2026-11-18 212 → 2026-12-25 215（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7bebd20ed06d` · [字段定义](../../DATASET.md)*
