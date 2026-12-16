# study8677/repobrain

⭐ 1,365 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/study8677/repobrain) · [官网](https://github.com/study8677/repobrain/blob/main/docs/en/AGENT_CONTEXT.md) · 个人维护 · 中文 README

**为 AI 编码 agent 提供跨 IDE 的本地代码知识库与溯源问答**

在 Git 仓库本地构建 `.repobrain/` 知识层：`rb-refresh` 按模块部署多 agent 集群生成知识文档，`rb-ask` 将问题路由到对应模块 agent，回答附带源文件路径与行号。`rb-context` 可在多仓库间检索 HTTP、RPC 与事件依赖，且查询不调用模型。通过斜命令接入 Claude Code 与 Codex CLI，其他 IDE 经共享上下文文件、CLI 或 MCP 使用；支持无 API key 的 headless CLI 后端或 OpenAI 兼容 API。需 Python 3.10+ 与含提交的 Git 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `.repobrain/` 单一知识层被多个 IDE 与 agent 共享读取
- rb-ask 回答附源文件路径与行号，rb-context 依赖检索无需调用模型
- 经斜命令原生支持 Claude Code 与 Codex CLI，并提供可选 rb-mcp
- 更新分阶段生效，失败时保留上一可用知识版本

## 适用场景

- 让编码 agent 回答代码库问题时给出可溯源的文件与行号
- 在多个 IDE 间共享同一份代码知识上下文
- 一次查询追踪 HTTP、RPC 与事件在多个仓库中的依赖链
- 新人接手陌生代码库时快速了解架构与调用关系

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L26: **Cross-IDE repository knowledge engine for grounded codebase Q&A.** Same `.repobrain/` knowledge layer reads in ev
> L30: `rb-refresh` deploys a multi-agent cluster that autonomously reads your code — each module gets its own Agent that 
> L50: Architecture is **files + a live Q&A engine**, not plugins. Portable across any IDE, any LLM, zero vendor lock-in.

## 星数曲线

```mermaid
xychart-beta
    title "study8677/repobrain 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1359 --> 1366
    line [1362, 1363, 1362, 1360, 1361, 1362, 1363, 1361, 1362, 1361, 1363, 1364, 1365, 1365]
```

2026-11-17 1,362 → 2026-12-16 1,365（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `73cbba01fb9f` · [字段定义](../../DATASET.md)*
