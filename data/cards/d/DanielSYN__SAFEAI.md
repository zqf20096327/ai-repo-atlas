# DanielSYN/SAFEAI

⭐ 122 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/DanielSYN/SAFEAI) · 个人维护

**AI 安全审计 agent：从攻击者视角审计自有 Web 应用与 API**

开源桌面 AI 安全 agent，以外部攻击者视角审计用户自有的 Web 应用、API 与代码：执行侦察、漏洞发现，并以 file:line 位置、不可信输入与可观察结果三项证据证明可达性，导出 Markdown、JSON 与 SARIF 报告并按 CVSS 分级。机制上采用 proof ledger 只保留被证明的发现，子 agent 并行 fan-out（默认 10 个、可两级嵌套），写报告前执行清理与重放复核。四种审批模式控制命令执行权限，仅走 loopback、无遥测。运行需 Node.js 18+，模型端点需用户自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- proof ledger 机制：仅带 file:line、来源与可观察结果的发现进入报告，未证明项标记 not proven
- 子 agent 并行 fan-out（默认 10 个、两级嵌套）与实时 mission 编排视图
- 导出 Markdown/JSON/SARIF，CVSS 分级，适配 GitHub code scanning
- Ask/Auto/Plan/Full auto 四级审批模式与 scope 硬限制守卫

## 适用场景

- 对自己的 Web 应用与 API 做安全测试并出具修复报告
- 安全代码审查：追踪不可信输入到 sink 并证明可达性
- 事件响应分诊：从日志构建时间线并给出处置步骤
- 编写 Sigma、YARA、Suricata 等检测规则与加固建议

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **safeAI is an open-source AI security agent that audits your own web apps, APIs and code from an external attacker'
> L67: 1. An endpoint that speaks the Anthropic Messages API (`POST /v1/messages`).

## 星数曲线

```mermaid
xychart-beta
    title "DanielSYN/SAFEAI 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 23 --> 132
    line [32, 123, 122, 122]
```

2026-12-10 32 → 2026-12-17 122（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b413be12b96d` · [字段定义](../../DATASET.md)*
