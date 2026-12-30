# dbr0vskyi/tempergraph

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dbr0vskyi/tempergraph) · [官网](https://tempergraph.dev/) · 个人维护

**给 AI agent 工作流加规则校验与人工门控的流程引擎**

基于 LangGraph 的开源工作流引擎：用户以声明式数据描述步骤、门控与流向，引擎将其编译为可持久化的状态图，通过 Claude Code 无头会话逐步执行。核心机制为结果先行（outcome.json 声明合格标准）、确定性检查先于模型评审、独立 judge 只验证不改稿、规则门控决定重试/回退/暂停；运行可跨重启存续，内置成本追踪、运行记录、评审报告与 judge 校准的自我改进循环。要求 macOS/Linux、Python 3.11+ 与已登录的 Claude Code；项目处于 pre-release，存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 结果先行的 outcome 声明与逐门控验证（检查/judge/门）
- 确定性检查先于模型评审，judge 不可编辑工作内容
- 运行可在暂停处等待人工决策并支持跨重启恢复
- 内置成本追踪、运行记录与成对试验的自我改进循环

## 适用场景

- 把发布清单等已有流程转成带校验的自动化工作流
- 需要人工审批点嵌入 AI 工作流的场景
- 追踪 AI 工作流的成本与人工介入频率
- 对 judge 评分进行校准后再把工作流投入稳定运行

## 场景标签

`工作流自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open-source workflow engine for AI agents. You describe a job as a graph of steps. It runs Claude Code through th
> L11: built on LangGraph
> L67: tempergraph is an opinionated Python engine on LangGraph that builds the practices of careful AI engineering into t

## 星数曲线

```mermaid
xychart-beta
    title "dbr0vskyi/tempergraph 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `62ffc1fe0247` · [字段定义](../../DATASET.md)*
