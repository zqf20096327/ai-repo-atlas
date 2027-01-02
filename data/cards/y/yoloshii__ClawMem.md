# yoloshii/ClawMem

⭐ 216 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yoloshii/ClawMem) · 个人维护

**面向 AI agent 的本机记忆层：检索、hooks 与 MCP 服务一体的本地系统**

以本地 SQLite 存储为统一 vault 的记忆层，面向 Claude Code、OpenClaw、Hermes 等 agent 运行时。集成方式包括 Claude Code hooks、MCP server（兼容任意 MCP 客户端）、OpenClaw 原生插件与 Hermes MemoryProvider 插件，各路径写入同一 vault。检索为多信号混合架构：BM25、向量搜索、倒数排序融合、查询扩展与 cross-encoder 重排，另含复合评分（时间衰减、置信度、共激活强化）、意图分类与语义/时间/因果多图遍历。使用本地 GGUF 模型从会话记录抽取决策与偏好，无需 API key 与云服务。TypeScript/Bun 编写，MIT 许可，支持 npm 或源码安装，Windows 建议经 WSL2 运行。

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

- 四条集成路径（Claude Code hooks / MCP server / OpenClaw 插件 / Hermes 插件）共享同一本地 vault
- 混合检索：BM25 + 向量 + 倒数排序融合 + 查询扩展 + cross-encoder 重排
- 本地 GGUF 观察模型抽取决策/偏好/里程碑，无 API key、无云依赖
- 提示注入防护、矛盾检测与跨实体合并保护等安全机制

## 适用场景

- 让编码 agent 在多个会话间保留决策与偏好记忆
- 导入 Claude Code/ChatGPT/Slack 对话导出并提取结构化事实
- 为 MCP 兼容客户端提供本地记忆检索工具
- 跨运行时（Claude Code/OpenClaw/Hermes）共享同一项目的记忆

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
    x-axis ["2026-11-25", "2026-12-13", "2026-12-15", "2026-12-28", "2027-01-02"]
    y-axis "stars" 211 --> 217
    line [212, 214, 215, 216, 216]
```

2026-11-25 212 → 2027-01-02 216（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7ff3801b5435` · [字段定义](../../DATASET.md)*
