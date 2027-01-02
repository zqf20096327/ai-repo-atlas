# yoloshii/ClawMem

⭐ 216 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yoloshii/ClawMem) · 个人维护

**为 AI 编码代理提供设备端记忆层：检索、钩子与 MCP 服务**

面向 Claude Code、OpenClaw、Hermes 等 AI 代理的本地记忆层：将 markdown 笔记与项目文档转为可检索的持久记忆，融合 BM25+向量+重排序的多信号混合检索、复合评分、意图分类与多图遍历，通过本地 GGUF 模型从会话记录中抽取决策/偏好等事实。所有路径写入同一本地 SQLite 库，经 hooks、MCP 服务器或插件接入，全程无需 API key 与云服务。TypeScript/Bun 实现，MIT 许可；Windows 原生支持不推荐，建议 WSL2。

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

- 混合检索：BM25+向量搜索+倒数排名融合+查询扩展+交叉编码器重排序
- 通过 hooks、MCP 服务器、OpenClaw/Hermes 插件多路径接入，共享同一本地 SQLite 库
- 本地 GGUF 观察模型从会话转录中捕获决策/偏好/里程碑
- 支持意图分类、因果图遍历与自演化记忆笔记

## 适用场景

- 让编码代理跨会话记住项目决策与偏好
- 导入 Claude Code/ChatGPT/Slack 对话导出并抽取结构化事实
- 为多个代理运行时共享同一份本地记忆库
- 无需云服务的本地优先代理记忆方案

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b5625979a1dd` · [字段定义](../../DATASET.md)*
