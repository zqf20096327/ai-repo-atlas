# metacognitionai/zeos

⭐ 32 · Python · AGPL-3.0 · 推送 2026-11-20 · [GitHub](https://github.com/metacognitionai/zeos) · [官网](https://github.com/metacognitionai/zeos/tree/main/docs/ProjectDescription) · 组织维护

**给 LLM 任务提供内核级调度与确定性回放的 transformer 操作系统**

ZEOS 以实时操作系统的结构来编排由 transformer 驱动的复杂系统：任务描述符层级由内核调度，中断驱动抢占式切换（在一个 token 边界内发生），管道同时承担数据流与阻塞式调度，挂起任务栈支持恢复；恢复时内核注入世界变化的 diff。文本内容携带来源环级别，效果在管道边界做能力检查，将提示注入归为受管理的故障类别。初始版本覆盖 jobs、interrupts 和 pipes，公开 API 与日志格式可能在版本间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内核负责优先级抢占调度，任务阻塞于管道且零成本轮询
- 文本携带来源环，管道边界做能力检查以管理提示注入
- 每次执行逐行记录日志事件（journal），支持确定性回放
- 内核与具体模型解耦：Claude API 与本地 llama.cpp 可互换

## 适用场景

- 用优先级抢占方式编排多个 LLM 代理任务的实时协作
- 需要逐事件日志与可复现行为的 LLM 程序开发
- 研究结构性防御提示注入的机制

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: ZEOS programs complex, real-time, transformer-mediated systems the way real-time
> L10: operating systems are programmed: a hierarchy of task descriptors scheduled by a
> L23: - **Scheduling belongs to a kernel, not the model** -- jobs block on pipes at zero

## 星数曲线

```mermaid
xychart-beta
    title "metacognitionai/zeos 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-12-02", "2026-12-04", "2026-12-08"]
    y-axis "stars" 26 --> 33
    line [27, 28, 29, 30, 31, 32, 32]
```

2026-11-08 27 → 2026-12-08 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `78db46bf2374` · [字段定义](../../DATASET.md)*
