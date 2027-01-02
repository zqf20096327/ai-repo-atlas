# yagobski/agentleak

⭐ 410 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**LLM agent 隐私泄露检测工具：审计执行痕迹并在 CI 设门禁**

面向 LLM agent 与多 agent 系统的隐私测试工具，以 Python SDK、CLI、pytest 插件、GitHub Action 和 MCP 工具形式提供。它审计完整执行痕迹的 8 类通道（工具调用、共享内存、agent 间消息、日志、生成文件等），检测个人数据与机密外泄，输出确定性 AgentRisk 风险指数与默认脱敏的报告，并按 GDPR Art. 9 等映射合规控制。核心本地运行、无模型依赖、无网络请求；含 491 个场景、红队插件、运行时网关、静态代码扫描与本地 Web 平台。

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

- 审计 8 类执行通道，避免仅查最终答案而漏掉内部泄露
- AgentRisk 风险指数闭式计算、可逐位复现，无需 LLM 与网络
- 支持 Base64/ROT13/跨消息拆分等编码与拆分泄露检测
- CI 门禁：GitHub Action、SARIF、PR 评论、pytest 标记

## 适用场景

- 在 CI 中为 agent 项目设置隐私泄露门禁
- 审计多 agent 系统中数据在内存与消息间的流转路径
- 用红队插件评估 agent 在注入类攻击下的泄露率
- 让编码 agent 通过 MCP 工具自测并修复隐私问题

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L38: AgentLeak audits the **whole execution trace**, channel by channel, and tells you
> L45: |Where it runs|often a hosted API|on your machine: no LLM, no network, no telemetry in the core|
> L107: |**Interop**|`agentleak import` scores LangSmith, promptfoo, Inspect AI, garak and PyRIT output channel by channel

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 457
    line [11, 173, 172, 173, 172, 171, 170, 416, 417, 416, 414, 412, 411, 412, 411, 410, 410]
```

2026-12-04 11 → 2027-01-02 410（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `36d8f8782d2b` · [字段定义](../../DATASET.md)*
