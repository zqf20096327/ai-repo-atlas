# adhit-r/fairmind

⭐ 20 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/adhit-r/fairmind) · [官网](https://www.fairmind.xyz) · 个人维护

**开源 AI 治理平台：为模型与 agent 生成可审计的合规证据链**

以工作流形式运行 AI 治理的平台：将 51 个治理框架（ISO/IEC 42001、NIST AI RMF、EU AI Act 等）分解为需求并映射到 29 个通用控制，运行 109 种评估（公平性、数据漂移、提示注入、PII 泄漏、agent 配置检查等），在发布关卡输出 go/conditional_go/no_go 判定。agent 仅起草工作步骤，人在每个关卡批准或拒绝；每步记录到哈希链账本，可离线核验。面向需要准备审计证据的 AI 团队与审计人员；状态为 alpha，不提供合规认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 51 个框架目录，38 个已分解需求，539 条需求经 922 条交叉映射条目关联
- 109 种评估：上传文件分析、对在线端点发送探测、检查 agent/MCP 配置
- 发布关卡五项检查与 EU AI Act 第 5 条筛查，输出 go/conditional_go/no_go
- 哈希链账本记录决策，支持 fairmind verify 离线核验证据包

## 适用场景

- 为 AI 系统上线准备满足多个治理框架的评估证据
- 在 CI 中设置发布关卡，阻断存在未决问题的发布
- 向审计人员导出可离线核验的检查包
- 检查 agent 平台配置中的高风险工具与 MCP 服务器问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: FairMind: open-source agentic AI governance platform
> L22: FairMind governs AI systems, including LLM applications and AI agents, by running governance as **workflows**. Each
> L45: |**Release gate**|Five checks (fairness, data governance, human oversight, monitoring, environmental) give `go`, `c

## 星数曲线

```mermaid
xychart-beta
    title "adhit-r/fairmind 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-20", "2026-12-25"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-11-26 16 → 2026-12-25 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `939a47d6855c` · [字段定义](../../DATASET.md)*
