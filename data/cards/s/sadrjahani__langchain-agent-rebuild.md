# sadrjahani/langchain-agent-rebuild

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sadrjahani/langchain-agent-rebuild) · 个人维护

**用 LangChain 重建从零实现 ReAct agent 的对照项目**

将作者的 from-scratch ReAct agent 用 LangChain 重建，用于两者并排对比。当前为骨架状态，路线图见 GitHub issues；架构含 Agent 会话状态与会话检查点组件，通过 uv 同步依赖、配置 .env、拉取 phi4-mini 模型后以 Python 模块方式运行。对比与局限部分（第 7 阶段）尚未完成，指向 docs/comparison.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 LangChain 重建 from-scratch ReAct agent 并做对照
- 目标架构含 Agent 会话状态与会话检查点
- 基于 uv 的快速启动流程与 .env 配置

## 适用场景

- 对比 from-scratch 实现与 LangChain 实现的 ReAct agent
- 作为 LangChain agent 项目的骨架起步

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L2: Rebuild of react-agent-from-scratch with LangChain, for a fair side-by-side comparison.
> L5: Skeleton. See roadmap issues on GitHub.

## 星数曲线

```mermaid
xychart-beta
    title "sadrjahani/langchain-agent-rebuild 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `38b077333813` · [字段定义](../../DATASET.md)*
