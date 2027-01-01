# professorpalmer/Puppetmaster

⭐ 509 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/professorpalmer/Puppetmaster) · 个人维护

**为多 agent 编排提供持久化状态的控制平面**

以持久化任务的形式运行工程工作：agent 将任务交给 Puppetmaster 后，它启动独立的子进程 worker，按路由策略把任务分发给模型，并将带类型的结果存入 SQLite。用户可事后检查任务、恢复执行或零模型成本读取结果。支持任意 harness/CLI 或直接的 provider API，内置 agentic 适配器只需 API key；提供仪表盘、移动端查看、CLI、MCP 工具面、预算限额与 CodeGraph 可选代码索引。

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

- 任务路由到独立 worker，结果持久化于 SQLite，可恢复与免模型成本读取
- 模型路由策略与模型注册表，附成本路由与持久化重试的 SWE-bench Lite 研究数据
- pipx/pip 安装，setup 命令写入 MCP 工具、规则与 hooks
- 文档中含与 LangGraph、CrewAI 及原生 subagents 的对比章节

## 适用场景

- 让多个 agent worker 并行完成 review、swarm、implement 类任务
- 任务中断后恢复执行并事后审计每步产出
- 通过预算限额控制 agent 集群的模型花费

## 场景标签

`Agent 框架` `多智能体` `模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: Puppetmaster runs engineering work as durable jobs. It is universal for any harness or CLI, or a plain provider API.
> L10: Your agent gives Puppetmaster a task. Puppetmaster starts independent workers, routes each task to a model, and sto
> L44: |Flows|Write one graph. Puppetmaster walks it, wakes you when it is done, and writes one page to review and sign|

## 星数曲线

```mermaid
xychart-beta
    title "professorpalmer/Puppetmaster 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 485 --> 511
    line [487, 488, 489, 491, 492, 493, 494, 495, 494, 495, 507, 508, 509]
```

2026-12-03 487 → 2027-01-01 509（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `20b14b37ad72` · [字段定义](../../DATASET.md)*
