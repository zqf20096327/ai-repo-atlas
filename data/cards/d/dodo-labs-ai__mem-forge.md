# dodo-labs-ai/mem-forge

⭐ 106 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/dodo-labs-ai/mem-forge) · [官网](https://dodolabs.dev/memforge) · 组织维护

**为编码 agent 提供团队知识记忆层的 MCP 服务器**

把团队的 wiki、工单与聊天（Confluence、Jira、Teams、Notion、GitHub 文档等）预先同步并在本机建为单一记忆库，同步时由模型把来源抽取为带条件与例外的精确事实，每条事实附引用与原文链接；持续检测过时与冲突事实并在下次同步时保留、替换或退役。Agent 通过 MCP 按关键词与（可选嵌入模型）语义检索，结果不含文档全文，需要时再取原文。开源版单用户、仅监听本机、需 Docker Compose 与模型 API key；托管团队版在waitlist中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同步时由模型将文档抽取为带引用的精确事实记忆
- 持续检测过时与冲突事实，冲突时同时给出并标注
- 通过 MCP 供 Claude Code/Codex 插件检索，结果可溯源到原文
- 检索结果不含全文，按需取原文以控制上下文

## 适用场景

- 让新成员的编码 agent 第一天就了解团队决策与惯例
- 把 Confluence/Jira/Teams 分散知识聚合为 agent 可搜索的记忆
- 文档变更后自动核查事实是否过时或冲突

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L34:  their conditions and exceptions. Agents search them over MCP by keyword, and by
> L135: 4. **Recall.** Agents search memory and open its sources over MCP.
> L141: MemForge sits between the systems where your team writes things down and the

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/mem-forge 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-28", "2026-12-05"]
    y-axis "stars" 3 --> 115
    line [12, 17, 26, 89, 104, 103, 104, 105, 106, 106]
```

2026-10-31 12 → 2026-12-05 106（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `722d919d01bc` · [字段定义](../../DATASET.md)*
