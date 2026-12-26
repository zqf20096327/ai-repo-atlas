# yagobski/agentleak

⭐ 412 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yagobski/agentleak) · [官网](https://www.agentleak.org) · 个人维护

**面向 LLM agent 开发者的隐私泄露审计工具：扫描八类通道并给出可复现风险评分**

以 Python SDK、CLI、GitHub Action 和 MCP 工具形式提供的 agent 隐私测试库：将 agent 执行轨迹归一化为八类通道（工具调用、共享内存、agent 间消息、日志、生成文件等），检测 PII、密钥、医疗、财务等九类敏感数据，输出掩码报告、泄露路径与基于 GDPR Art. 9 和 Québec Law 25 的 AgentRisk 风险指数。核心在本地运行、无需 LLM 与网络调用，支持 pytest 标记、SARIF 与 PR 评论的 CI 门禁。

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

- 八类执行通道逐一审计，识别答案干净但内部通道泄露的情况
- AgentRisk 风险指数闭式计算、确定性可复现
- 491 个内置场景与 6 个场景包，62 个红队插件 ID
- agentleak.proxy 运行时网关可在工具调用发出前允许/脱敏/阻断

## 适用场景

- 在 CI 中为 agent 项目设置隐私泄露门禁
- 审计自研 agent 工具调用与共享内存中的数据外泄
- 让编码 agent 通过 MCP 工具自测并修复隐私问题
- 用静态扫描排查代码中的泄露路径

## 场景标签

`模型评测` `网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  Privacy testing for LLM agents and multi-agent systems
> L38: AgentLeak audits the **whole execution trace**, channel by channel, and tells you
> L45: |Where it runs|often a hosted API|on your machine: no LLM, no network, no telemetry in the core|

## 星数曲线

```mermaid
xychart-beta
    title "yagobski/agentleak 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 0 --> 457
    line [11, 173, 172, 173, 172, 171, 170, 416, 417, 416, 414, 412]
```

2026-11-27 11 → 2026-12-26 412（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c0416d343ceb` · [字段定义](../../DATASET.md)*
