# waittim/MemoryCustodian

⭐ 27 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/waittim/MemoryCustodian) · [官网](https://www.zekun.blog/2026/07/01/memory-custodian/) · 个人维护

**给编码 Agent 提供仓库内持久化项目记忆的工具**

以纯 Markdown 文件（docs/memory/）在仓库中存储项目记忆——决策、约束、被否决方案、项目概览，并通过 manifest 规则按任务类别与显式 scope 路由有界的上下文包，替代向提示词堆塞内容。提供 Python 标准库实现的 CLI（read/forget/check/migrate 等命令），条目带稳定 ID 与证据要求，写入采用锁与事务日志，删除为预览优先。不使用 RAG 或向量库，零第三方运行时依赖，完全离线运行。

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

- 记忆以可审查、可 diff、可提交的纯 Markdown 存于仓库
- manifest 确定性路由上下文包，无 LLM 排序与嵌入
- Python stdlib only，零第三方运行时依赖，离线可用
- 写入用外部锁与事务日志，遗忘预览优先且界定擦除范围

## 适用场景

- 让新 Agent 会话无需重新学习仓库已有的架构决策
- 团队把项目约束与被否决方案纳入代码评审流程
- 控制多 Agent 协作时注入提示词的上下文体量
- 需要跨 Codex/Claude Code/Gemini 共享项目记忆的仓库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: MemoryCustodian helps agents remember what matters: decisions, constraints, rejected ideas, and project context — ac
> L7: It stores memory as plain Markdown in your repo and routes a bounded context pack using manifest rules, the supplied
> L219: - `adapters/`: Platform bootstrap snippets for Codex, Claude Code, Gemini, and generic agents.

## 星数曲线

```mermaid
xychart-beta
    title "waittim/MemoryCustodian 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-15", "2026-12-26"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-27 25 → 2026-12-26 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d5fc25b07359` · [字段定义](../../DATASET.md)*
