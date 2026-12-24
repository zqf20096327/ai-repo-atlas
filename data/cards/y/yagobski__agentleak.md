# yagobski/agentleak

⭐ 414 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**LLM Agent 隐私泄漏测试库：审计全执行链路并做 CI 门禁**

Python SDK/CLI/MCP 工具，用于检测 LLM Agent 与多 Agent 系统在 8 个通道（工具调用、共享记忆、Agent 间消息、日志、生成文件等）中的个人数据与密钥泄漏。核心机制：将执行轨迹归一化后按通道逐一扫描，输出闭式、可复现的 AgentRisk 风险指数（0–1，依据 GDPR Art.9 与魁北克 Law 25），报告默认脱敏，并支持 Base64/ROT13/拆分等编码泄漏检测。核心无需模型依赖、本地运行、无遥测。内置 10 个场景与 6 个基准包，提供 GitHub Action、pytest 标记、SARIF 等 CI 门禁，附带本地 Web 平台（SQLite 存储）。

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

- 8 通道全链路审计与逐通道 AgentRisk 闭式评分
- 检测编码/变形泄漏（base64、hex、ROT13、跨消息拆分）
- 491 个场景：10 内置 + 6 个基准包（AgentLeak Bench、PrivacyLens、AgentDojo 等）
- watch() 一段代码接入 LangChain/CrewAI/OpenAI Swarm 等，或经 OpenTelemetry span 无侵入采集

## 适用场景

- 在 CI 中对 Agent 设定隐私风险阈值，防止泄漏进入发布
- 审计多 Agent 系统内部通道的数据流出路径
- 让编码 Agent 通过 MCP 自测其产出是否存在泄漏

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7:  Privacy testing for LLM agents and multi-agent systems
> L104: |**Runtime gateway**|`agentleak proxy` allows, redacts or blocks a tool call before it is sent, and signs the evid
> L134: Requires Python 3.10 or newer. The core has no model dependency.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9ba9ee813ae0` · [字段定义](../../DATASET.md)*
