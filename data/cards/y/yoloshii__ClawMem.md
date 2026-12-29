# yoloshii/ClawMem

⭐ 216 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yoloshii/ClawMem) · 个人维护

**AI Agent 的本地设备记忆层：检索、钩子与 MCP 服务器**

以 TypeScript/Bun 实现的本地记忆系统，将 markdown 笔记、项目文档与会话记录转为 AI 编码 Agent 的持久记忆，通过 Claude Code hooks、MCP 服务器、OpenClaw 插件或 Hermes MemoryProvider 四种方式接入，共享同一 SQLite vault。混合检索栈组合 BM25、向量搜索、RRF 融合与 cross-encoder 重排，并包含意图分类、多图遍历、自演化记忆条目、矛盾检测与生命周期管理。全本地运行，无 API key、无云依赖；Linux/macOS/WSL2 完整支持，Windows 原生不推荐。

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

- 四条接入路径（hooks/MCP/OpenClaw 插件/Hermes 插件）共享同一本地 SQLite vault
- 混合检索：BM25 + 向量搜索 + RRF 融合 + 查询扩展 + cross-encoder 重排
- 本地 GGUF 观察模型从会话转录中捕获决策、偏好、里程碑
- 可选 llama-server 提供 GPU 推理，无 GPU 时 node-llama-cpp 进程内自动下载运行

## 适用场景

- 为 Claude Code 会话自动提供相关上下文与会话交接
- 多个 Agent（Claude Code/OpenClaw/Hermes）跨运行时共享项目记忆
- 导入 Claude Code、ChatGPT、Slack 等对话导出并做结构化事实提取

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **On-device memory for Claude Code, OpenClaw, Hermes, and AI agents.** Retrieval-augmented search, hooks, and an MCP
> L9: Integrates via Claude Code hooks, an MCP server (works with any MCP-compatible client), a native OpenClaw plugin, or
> L52: Runs fully local with no API keys and no cloud services. Integrates via Claude Code hooks and MCP tools, as a nativ

## 星数曲线

```mermaid
xychart-beta
    title "yoloshii/ClawMem 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-13", "2026-12-15", "2026-12-28", "2026-12-29"]
    y-axis "stars" 211 --> 217
    line [212, 214, 215, 216, 216]
```

2026-11-22 212 → 2026-12-29 216（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `be7a2e546582` · [字段定义](../../DATASET.md)*
