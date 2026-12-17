# yagobski/agentleak

⭐ 171 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**给 LLM agent 与多智能体系统做隐私泄漏测试的工具**

面向开发者的隐私泄漏测试工具，提供 Python SDK、CLI、pytest 集成、MCP 工具与本地 Web 平台。将 agent 执行轨迹归一化为 8 类输出通道（工具调用、共享内存、智能体间消息、日志等），用 9 类检测器识别敏感数据外泄，按 GDPR Art.9 与魁北克 Law 25 分级的 AgentRisk 指标打分，输出脱敏报告并支持在 CI 中设置通过门槛。分析默认本地运行，示例场景无需 API key；可选 Presidio NER 与 BYOK 的 llm_judge 检测器。报告映射 14 个合规框架的控制项，声明非法律认证。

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

- 审计 8 个执行通道：final answer 干净但工具调用/内存/消息/日志可能泄漏
- AgentRisk 风险指数按严重度加权并以密库密度归一化，含形式化性质检验
- 46 种编码/变体泄漏检测（base64/hex/URL 编码、反转、ROT13、拆分）
- watch() 上下文管理器适配任意框架，支持 OpenTelemetry span 自动捕获

## 适用场景

- 在 CI 中设置隐私泄漏门槛，阻止泄漏的 agent 版本发布
- 调试多智能体系统中泄漏源自哪个智能体（泄漏路径与拓扑图）
- 按 GDPR/HIPAA/欧盟 AI Act 等框架生成需审查的控制项清单

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7:  Privacy-leakage testing for LLM agents and multi-agent systems.
> L8:  Audit every execution channel, score it deterministically, gate it in CI.

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 0 --> 189
    line [11, 173, 172, 173, 172, 171]
```

2026-11-18 11 → 2026-12-17 171（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8b91e18aa5f7` · [字段定义](../../DATASET.md)*
