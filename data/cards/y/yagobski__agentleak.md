# yagobski/agentleak

⭐ 412 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**面向 LLM agent 的本地隐私泄漏测试 SDK/CLI/MCP 工具**

AgentLeak 对 agent 执行轨迹做逐通道审计：检查工具调用、共享内存、agent 间消息、日志、生成文件、用户输入与最终回答共 8 个通道，识别其中泄漏的个人信息与密钥，输出确定性 AgentRisk 风险指数、脱敏发现、泄漏路径与合规控制映射。核心在本地运行、不调用 LLM、无遥测。提供 Python SDK、pytest 插件、GitHub Action/SARIF CI 门禁、运行时代理网关与本地 Web 平台，另可通过 MCP 工具供编码 agent 自检。要求 Python 3.10+。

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

- 8 个执行通道的泄漏检测与确定性 AgentRisk 评分（0-1，可复现）
- 491 个内置场景与 6 个场景包，62 个红队插件覆盖 46 类攻击
- 支持 Base64/hex/ROT13 等编码及跨消息拆分泄漏的测量
- pytest 标记、GitHub Action、SARIF、PR 评论的 CI 门禁与 `agentleak proxy` 运行时网关

## 适用场景

- 在 CI 中设置隐私阈值门禁，拦截泄漏 agent 的发布
- 审计多 agent 系统中内部通道的数据外泄路径
- 让编码 agent 通过 MCP 工具自测并修复隐私问题
- 对接 LangChain/CrewAI/OpenTelemetry 等已有 agent 或追踪栈做本地分析

## 场景标签

`模型评测` `网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7:  Privacy testing for LLM agents and multi-agent systems
> L38: AgentLeak audits the **whole execution trace**, channel by channel, and tells you
> L45: |Where it runs|often a hosted API|on your machine: no LLM, no network, no telemetry in the core|

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 457
    line [11, 173, 172, 173, 172, 171, 170, 416, 417, 416, 414, 412, 412]
```

2026-11-28 11 → 2026-12-27 412（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `34078f3ecde6` · [字段定义](../../DATASET.md)*
