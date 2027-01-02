# DanielSYN/SAFEAI

⭐ 122 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/DanielSYN/SAFEAI) · 个人维护

**AI 安全审计 agent：以攻击者视角审计自有 Web 应用并出报告**

面向自有 Web 应用、API 与代码的桌面 AI 安全审计 agent：执行侦察、漏洞发现与可达性证明，仅将带 file:line、来源与可观测结果的发现写入报告，导出 Markdown、JSON 与 SARIF（含 CVSS 分级）。采用证据台账与并行子 agent 编排（默认 10 个），Ultra 无人值守运行并支持范围限定与写报告前的清理重放。本地回环运行，无账户与遥测，需自行提供 Anthropic Messages API 兼容端点与 API key。Electron 桌面应用，需 Node.js 18+。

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

- 证据台账机制：只有被证明的发现进入报告，未证实的标记为 not proven
- 并行子 agent 编排（1-24 个，默认 10），可两级派生 worker
- 一次解析输出 Markdown/JSON/SARIF，含 CVSS 向量分级
- 四种审批模式（Ask/Auto/Plan/Full auto）与范围硬限制

## 适用场景

- 对自己的 Web 应用和 API 做外部攻击者视角的安全测试
- 安全代码审查：追踪不受信输入到 sink 并证明可达性
- 事件响应分诊：从日志构建时间线并给出处置步骤
- 编写 Sigma/YARA/Suricata 检测规则与 SIEM 查询

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **safeAI is an open-source AI security agent that audits your own web apps, APIs and code from an external attacker'
> L67: 1. An endpoint that speaks the Anthropic Messages API (`POST /v1/messages`).
> L82: npm install

## 星数曲线

```mermaid
xychart-beta
    title "DanielSYN/SAFEAI 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 23 --> 132
    line [32, 123, 122, 123, 122, 122]
```

2026-12-10 32 → 2027-01-02 122（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `71351977c6d4` · [字段定义](../../DATASET.md)*
