# yagobski/agentleak

⭐ 414 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**为 LLM agent 检测数据泄露并生成合规报告的 Python 工具**

AgentLeak 以 Python SDK、CLI、pytest 插件与 GitHub Action 形式提供：将 agent 运行轨迹归一化为 8 个通道（工具调用/响应、共享内存、agent 间消息、日志、生成文件、用户输入、最终答案），用 9 类检测器识别 PII、密钥、医疗、金融等信息，计算确定性的 AgentRisk 风险指数（对标 GDPR Art.9 与 Québec Law 25），输出脱敏报告并作为 CI 门禁。核心无模型依赖、本地运行；含 491 个场景、红队插件、运行时代理网关与本地 Web 平台。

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

- 逐通道审计完整执行轨迹，含 base64/ROT13/拆分等编码泄露的检测
- AgentRisk 闭式风险指数，可复现，CI 退出码/SARIF/PR 评论门禁
- 491 个内置场景与六个场景包，红队 62 个插件 ID 覆盖 46 类攻击
- agentleak.watch() 接入 LangChain、LangGraph、CrewAI、OpenAI Swarm 等，另提供 MCP 工具与运行时代理网关

## 适用场景

- 在 CI 中拦截存在隐私泄露的 agent 发版
- 审计多 agent 系统中经共享内存与日志外泄的数据
- 用红队探测评估 agent 面对注入攻击的泄露率
- 为合规映射生成脱敏的泄露路径证据

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7:  Privacy testing for LLM agents and multi-agent systems
> L38: AgentLeak audits the **whole execution trace**, channel by channel, and tells you
> L45: |Where it runs|often a hosted API|on your machine: no LLM, no network, no telemetry in the core|

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 457
    line [11, 173, 172, 173, 172, 171, 170, 416, 417, 416, 414, 414]
```

2026-11-25 11 → 2026-12-24 414（+403）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f0b56a3e4e27` · [字段定义](../../DATASET.md)*
