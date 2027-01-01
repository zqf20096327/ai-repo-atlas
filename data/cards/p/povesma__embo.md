# povesma/embo

⭐ 13 · Shell · 推送 2026-12-20 · [GitHub](https://github.com/povesma/embo) · 个人维护

**为 Claude Code 提供规范驱动的 agentic 开发工作流插件**

以 Claude Code 插件形式安装的开发框架，提供 /embo:prd → tech-design → tasks → impl 的四阶段规范流程，配合 RLM 持久代码库索引与 claude-mem 跨会话记忆。核心机制为可回放 docs 树与会话幂等：决策与进度写入任务文档而非仅存于对话，由 /embo:wrapup 检测未落盘信息。运行时强制依赖 claude-mem 插件，需 Python 3.8–3.12、Node 20+ 及 bun/uv/jq 等依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段规范驱动命令：PRD→技术设计→任务→实现
- RLM 持久代码库索引 + claude-mem 跨会话记忆双上下文引擎
- 会话幂等：决策与进度落盘 docs 树，/embo:wrapup 强制检测
- 提供与其他 Claude Code 工作流插件的特性对比表

## 适用场景

- 在 Claude Code 中按 PRD→设计→任务流程规范推进功能开发
- 跨会话恢复项目上下文而不依赖对话历史
- 为大型任务生成可独立评审的文档树（PRD/设计/任务清单）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A spec-driven Claude Code workflow** —
> L9: > - **Category:** spec-driven development workflow for Claude Code
> L14: > - **Install:** **two plugins, inside Claude Code** — (1)

## 星数曲线

```mermaid
xychart-beta
    title "povesma/embo 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `da89d518f56e` · [字段定义](../../DATASET.md)*
