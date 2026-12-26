# rergards/mempalace-code

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rergards/mempalace-code) · [官网](https://pypi.org/project/mempalace-code/) · 个人维护

**给编码 AI 加本地长期记忆：索引代码库供 MCP agent 跨会话检索**

本地优先的编码 AI 记忆工具：一次性索引代码库后，通过 29 个 MCP 工具让任意 MCP 客户端跨会话检索架构决策、调试记录与 API 模式。机制包括语言感知挖掘（AST/正则/自适应分块）、带有效期窗口的时序知识图谱（SQLite 存储）、LanceDB 本地向量检索，以及读取 Claude Code、Codex CLI、ChatGPT 等对话导出。无 API key、无云端、一次性下载嵌入模型后完全离线运行；README 建议与已有手工记忆文件互补使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 个 MCP 工具，支持 minimal/kg/code/notes/full 等配置档案
- 时序知识图谱：带有效期窗口记录随时间变化的事实
- 语言感知挖掘：AST 与自适应分块覆盖多种语言与配置文件
- 导入 Claude Code/Codex/Gemini CLI/ChatGPT/Slack 等对话与日志导出

## 适用场景

- 让 AI 编码助手在多轮会话间记住项目的架构决策与调试上下文
- 减少 agent 反复读取仓库消耗的 token
- 把对话导出中的经验沉淀为可检索的知识库
- 多个代码库间跨项目检索相关模式

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L18:  29 MCP Tools Any MCP-capable agent search, store, traverse · static profiles
> L185: mempalace-code **indexes it once** into a local vector store, then an MCP-capable AI can retrieve it in millisecon

## 星数曲线

```mermaid
xychart-beta
    title "rergards/mempalace-code 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `cfcec429e909` · [字段定义](../../DATASET.md)*
