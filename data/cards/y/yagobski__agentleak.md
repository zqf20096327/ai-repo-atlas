# yagobski/agentleak

⭐ 416 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**给 LLM Agent 做隐私泄露测试的 Python SDK/CLI**

面向 LLM Agent 与多智能体系统的隐私测试工具：审计完整执行轨迹，覆盖工具调用与响应、共享记忆、Agent 间消息、日志、生成文件、用户输入与最终答案共 8 个通道，识别 PII、密钥、医疗、财务等信息，输出确定性 AgentRisk 风险指数与脱敏报告。核心在本地运行、无模型依赖、无遥测；提供 pytest 标记、GitHub Action、SARIF 与 PR 评论等 CI 门禁，并附运行时网关、静态代码扫描、红队模块与本地 Web 平台。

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

- 审计 8 个执行通道，最终答案干净也不会掩盖内部泄露
- AgentRisk 风险指数闭式可复现，依据 GDPR Art. 9 与 Québec Law 25
- 核心本地运行：无 LLM、无网络、无遥测
- CI 门禁（GitHub Action/SARIF/pytest 标记）与运行时网关、MCP 自测工具

## 适用场景

- 在 CI 中为 Agent 项目设置隐私门禁，防止带 PII 的运行合入
- 审计多智能体系统内部消息与共享记忆中的数据泄露路径
- 让编码 Agent 通过 MCP 工具自测并修复泄露问题
- 对已有 promptfoo/garak 等评测输出按通道重新打分

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7:  Privacy testing for LLM agents and multi-agent systems
> L45: |Where it runs|often a hosted API|on your machine: no LLM, no network, no telemetry in the core|
> L140: `agentleak.watch()` works with LangChain, LangGraph, CrewAI, OpenAI Swarm and the

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 457
    line [11, 173, 172, 173, 172, 171, 170, 416, 417, 416, 416]
```

2026-11-23 11 → 2026-12-22 416（+405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `31de1b290a9e` · [字段定义](../../DATASET.md)*
