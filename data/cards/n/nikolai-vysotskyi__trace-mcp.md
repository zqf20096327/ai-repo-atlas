# nikolai-vysotskyi/trace-mcp

⭐ 216 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nikolai-vysotskyi/trace-mcp) · [官网](https://trace-mcp.com) · 个人维护

**给 AI 编码 agent 提供代码依赖图谱的 MCP 服务器**

trace-mcp 对代码库一次性构建框架感知的跨语言依赖图（91 个框架集成、81 种语言、183 个工具），通过 MCP 协议提供给 Claude Code、Cursor 等编码 agent，使 agent 用预计算结构替代反复读取文件。附带的 get_change_impact、query_decisions、plan_turn 等工具支持影响分析、决策记忆检索与跨会话上下文。同一引擎也可索引 Obsidian/Logseq 等 markdown 知识库。提供 npm CLI 与可选 Electron 桌面应用（GPU 图谱浏览器）。README 报告审阅 PR 时输入 token 中位数降低 86.9%，并注明理解率与误报率的盲测结果。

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

- 一次性构建框架感知依赖图，经 MCP 提供给任意兼容 agent
- 183 个工具覆盖影响分析、请求流追踪、决策记忆与跨会话检索
- 同一引擎可索引 markdown 知识库（wikilink/标签/embed 变为图边）
- 可选 Electron 桌面应用含 GPU 加速图谱浏览器与一键接入客户端

## 适用场景

- 让编码 agent 审阅 PR 时减少重复读文件的 token 消耗
- 改动模型或 API 前查询跨语言影响范围
- 在大型代码库中追踪从路由到页面的请求流
- 让 agent 同时查询代码图与 Obsidian 笔记

## 场景标签

`编码 Agent` `知识图谱` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: trace-mcp indexes what your agent keeps re-reading, and serves the answer instead. Context to review one pull reques
> L81: trace-mcp builds a **cross-language dependency graph** from your source code and exposes it through the Model Conte

## 星数曲线

```mermaid
xychart-beta
    title "nikolai-vysotskyi/trace-mcp 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-26"]
    y-axis "stars" 203 --> 217
    line [204, 206, 205, 209, 210, 211, 216]
```

2026-11-19 204 → 2026-12-26 216（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6520d6fa1874` · [字段定义](../../DATASET.md)*
