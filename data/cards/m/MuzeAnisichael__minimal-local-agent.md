# MuzeAnisichael/minimal-local-agent

⭐ 111 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/MuzeAnisichael/minimal-local-agent) · [官网](https://github.com/MuzeAnisichael/minimal-local-agent/tree/main/docs#readme) · 个人维护 · 中文 README

**本地优先的 Agent 执行内核：可审计、可恢复、可回滚**

以 Python CLI 形式提供的有状态 Agent 执行内核，自建"规划→执行→校验"循环，PydanticAI 仅作模型调用层。每步写入事件与检查点，工具调用经幂等账本执行，支持中断续跑、失败补偿（逆序撤销文件写入）与产物溯源（trace 回溯到工具与模型调用）。内置文件工具与 MCP 白名单工具（stdio/HTTP），按角色配置模型链，四项调用预算控制成本。默认连本地 Ollama，写文件前默认显示 diff 询问。提供按任务族的评测集，可注入故障对比四种策略的成功率与恢复率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 幂等账本 + 检查点：中断续跑、对账、失败补偿撤销文件写入
- 事件轨迹支持从任意产物回溯到工具调用与模型调用
- MCP 白名单工具接入（stdio / Streamable HTTP），标注读/写
- 离线评测集可注入故障，对比基础/记忆/恢复/全量四种策略

## 适用场景

- 本地运行文件修改类 Agent 任务，且要求可审计、可回滚
- 需要进程中断后从检查点恢复长任务
- 对比不同恢复与记忆策略在故障注入下的成功率与成本
- 接入 MCP 工具并限制可暴露的工具范围

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一个有状态的 Agent 执行内核，采用“大模型 + 工具”的混合架构。运行时自己掌握“规划 → 执行 → 校验”循环：
> L7: PydanticAI 只用作模型调用层（`Model.request`），循环、状态和工具执行都在本项目内。
> L20: |MCP 接入|官方 `mcp` SDK，支持 stdio 和 Streamable HTTP；只暴露白名单工具，并标注读 / 写|

## 星数曲线

```mermaid
xychart-beta
    title "MuzeAnisichael/minimal-local-agent 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 110 --> 122
    line [121, 113, 112, 111, 111]
```

2026-11-26 121 → 2026-12-25 111（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4b3b6cad09df` · [字段定义](../../DATASET.md)*
