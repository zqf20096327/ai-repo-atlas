# Deploynet2003/agentops

⭐ 572 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Deploynet2003/agentops) · [官网](https://deploynet2003.github.io/agentops/) · 个人维护

**面向 ML 工程师的 AI agent 观测与评测工具参考页**

面向在 AI 产品团队中调试 agent 运行的 ML 工程师，覆盖 agent 链路的追踪日志、会话回放与回归测试套件。README 以用户问答形式描述典型工作流：在 SDK 接入 agent 入口后，通过仪表盘按项目与环境标签（staging/prod）管理追踪，配置采样规则，按消息逐步回放失败会话查看 span 时间线，并将失败 trace 固化为带断言的回归测试。README 未提供安装命令或代码，定位为 Windows 10/11 上的参考页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 运行的 trace 日志与 span 时间线查看
- Session Replay 按消息逐步回放（含工具输入输出）
- 从失败 trace 生成断言式回归测试套件
- 按环境标签与采样规则管理追踪数据

## 适用场景

- 调试多步 agent 运行并定位出错的工具调用链
- 发版前用回归测试套件验证 agent 行为
- 按环境隔离追踪数据并跟踪 token 成本

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Agentops - agent trace logging, session replay, regression test suites, AI evaluation
> L19: A is an ML engineer at a six-person AI product team, roughly two years into Agentops. Most days involve tracing mul

## 星数曲线

```mermaid
xychart-beta
    title "Deploynet2003/agentops 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 623
    line [54, 182, 265, 381, 436, 493, 557, 572, 572]
```

2026-12-24 54 → 2027-01-02 572（+518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `c52ca4789a4e` · [字段定义](../../DATASET.md)*
