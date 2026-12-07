# richarvey/OmniMem

⭐ 109 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/richarvey/OmniMem) · [官网](https://omnimem.org) · 个人维护

**为 AI agent 提供跨会话持久语义记忆的自托管 MCP 服务器**

单个 Rust 二进制（SQLite 存储、内置本地嵌入模型与 RSS 抓取）实现的 MCP 记忆服务器，为跨会话、跨项目的 agent 提供五类记忆：情节、项目上下文、知识、偏好与编译技能。特色机制包括记录失败尝试的 graveyard、经验评分、记忆生命周期、矛盾检测与 propose-and-accept 门控的技能编译器。桌面以托盘应用运行，服务器端可用 deb/rpm/Docker。嵌入模型 all-MiniLM-L6-v2 经 ONNX Runtime 本地运行，无需 GPU；可选接入 Anthropic API key 启用 Haiku 事实抽取、查询扩展与 RSS 摘要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类记忆统一检索，召回评分含生命周期、经验权重与信任因子
- Claude Code hooks 在会话开始注入简报、运行前拦截已知死路
- 本地嵌入（all-MiniLM-L6-v2/ONNX），无需 API 调用与 GPU
- 支持 49 个 MCP 工具，兼容 claude.ai、Cursor、Copilot 等多个 agent

## 适用场景

- 让编码 agent 记住项目决策与失败教训，避免重复踩坑
- 多台机器、多个 agent 共享同一份持久记忆
- 把 RSS 订阅文章沉淀为可检索知识与技能

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: OmniMem fixes that. It gives your AI agent a memory that lasts across sessions, projects and machines, over MCP, so
> L40: OmniMem 7 is a single binary. The MCP server, the memory engine, the embedding model, RSS ingestion and the databas
> L119: One memory for all of them: claude.ai, Claude Code, Claude Desktop, Cursor, GitHub Copilot, GitLab Duo, AWS Kiro, 

## 星数曲线

```mermaid
xychart-beta
    title "richarvey/OmniMem 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 57 --> 113
    line [61, 63, 84, 91, 95, 98, 100, 103, 104, 105, 108, 109, 109]
```

2026-11-07 61 → 2026-12-07 109（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `30db63f959fb` · [字段定义](../../DATASET.md)*
