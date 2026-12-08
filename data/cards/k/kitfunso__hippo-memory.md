# kitfunso/hippo-memory

⭐ 805 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为多个编码 agent 提供仓库内共享记忆存储的工具**

在项目内建立 .hippo/ 记忆库（SQLite 加 markdown 镜像），用会话结束 hook 捕获用户纠正的规则与错误，供其他 agent 会话加载；关键词召回默认零模型调用，可选本地 Transformers.js 嵌入做语义检索，支持记忆衰减、弱化、取代机制。通过 MCP server、hooks、插件接入 Claude Code、Codex、Cursor、Gemini CLI 等 15+ 编码 agent。npm 全局安装，Node.js 22.16+，零运行时依赖。团队版按开发者月费提供 SSO/SCIM 等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个仓库级存储被所有 agent 共享读写，切换 agent 不丢规则
- 存储默认零 LLM 调用，关键词召回无网络请求
- 记忆衰减/弱化/supersede 机制与本地 dashboard 管理
- 支持本地嵌入（Transformers.js，约 480MB）或 API 嵌入（OpenAI/Voyage/Cohere 可选）

## 适用场景

- 在多个编码 agent 之间共享我教过的项目规则
- 让团队把 agent 记忆提交进 git 一起评审
- 审计 agent 记忆中过时或错误的条目

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L162: |Any MCP client|`hippo mcp`, 13 tools|
> L177: - **Today:** a team server that shares one store over MCP, with API keys, roles, an audit log, and Slack and GitHu

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 789 --> 806
    line [790, 792, 793, 794, 795, 794, 793, 795, 796, 799, 801, 802, 803, 805, 805]
```

2026-11-08 790 → 2026-12-08 805（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `68de17448835` · [字段定义](../../DATASET.md)*
