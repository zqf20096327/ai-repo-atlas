# yagobski/agentleak

⭐ 417 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**给 LLM agent 做隐私泄漏测试的 Python SDK/CLI/MCP 工具**

审计 agent 执行轨迹的隐私测试工具：将运行事件归一化到 8 个通道（工具调用/响应、共享内存、agent 间消息、日志、生成文件等），用 9 类检测器（PII、密钥、医疗、财务等）定位泄漏路径，输出确定性 AgentRisk 风险指数（0–1，闭式公式）与脱敏报告。核心本地运行、无 LLM、无网络；内置 491 个测试场景与 62 个红队插件，提供 pytest 标记、GitHub Action、SARIF 等 CI 门禁，以及本地 Web 平台与 MCP 工具。需 Python 3.10+。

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

- 8 通道全轨迹审计，避免仅检查最终答案漏掉内部泄漏
- AgentRisk 确定性评分，依据 GDPR Art. 9 与 Québec Law 25 分级
- 识别 base64/ROT13/拆分等编码与混淆泄漏，含泄漏路径拓扑追踪
- 支持 pytest 标记、GitHub Action、SARIF 与 PR 评论等 CI 门禁形式

## 适用场景

- 把隐私检查接入 CI，让带泄漏的 agent 变更在合并前失败
- 审计多 agent 系统中数据经由内存、消息、日志的流向
- 让编码 agent 通过 MCP 自测并修复自己代码中的泄漏
- 用内置 491 个场景对 agent 做隐私基准测试

## 场景标签

`模型评测` `网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7:  Privacy testing for LLM agents and multi-agent systems
> L38: AgentLeak audits the **whole execution trace**, channel by channel, and tells you
> L45: |Where it runs|often a hosted API|on your machine: no LLM, no network, no telemetry in the core|

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 457
    line [11, 173, 172, 173, 172, 171, 170, 416, 417]
```

2026-11-21 11 → 2026-12-20 417（+406）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `39d5113302de` · [字段定义](../../DATASET.md)*
