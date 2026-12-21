# YanpengQi7/ai-reliability-copilot

⭐ 74 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/YanpengQi7/ai-reliability-copilot) · [官网](https://ai-reliability-copilot.vercel.app) · 个人维护 · 中文 README

**给 on-call/SRE 的事件调查副驾：粘贴告警返回带引证诊断**

面向生产事故响应的只读 Agent 工具：输入告警、日志、指标或 on-call 笔记，自动收集 metrics/logs/deploys/runbooks 证据，输出含严重级、排序假设、引证依据、缓解与回滚方案、复盘草稿等 9 个部分的结构化报告，每条结论链接到证据。提供 Web 应用、CLI 与 MCP 服务器三种入口；提示词变更通过多轮盲评的 LLM 评测管道度量（5 场景 × 中英 × 重复运行），并记录不确定性与失败案例。需 Node.js 22+，可配置 Supabase 获得持久化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 Agent 收集 metrics/logs/deploys/runbooks 并输出带引证的 9 段结构化诊断
- 提示词变更用重复盲评（LLM judge + 5 维评分）度量，报告 mean ± std
- 证据工作区支持缺失/冲突引用审计与凭据自动脱敏
- Web/CLI/MCP 三种使用方式，报告可导出 Markdown/JSON

## 适用场景

- on-call 收到告警后快速获得带证据的根因假设与缓解步骤
- 事故响应中分配 owner 并跟踪调查、缓解、后续动作
- 以 MCP 工具形式接入现有 AI 客户端查询 runbook 与历史事故
- 对提示词改动做可复现的回归评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Paste an alert. A read-only agent pulls metrics, logs, deploys and runbooks, then returns a cited diagnosis, a sever
> L15: Give it an incident, alert, logs, metrics, or on-call notes. It produces a structured response with severity, ranke
> L69: - **AI SDK** with `streamObject` + Zod schema for guaranteed structured output

## 星数曲线

```mermaid
xychart-beta
    title "YanpengQi7/ai-reliability-copilot 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-13", "2026-12-16", "2026-12-21"]
    y-axis "stars" 73 --> 83
    line [81, 82, 74, 74]
```

2026-11-22 81 → 2026-12-21 74（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `96165b50e6fa` · [字段定义](../../DATASET.md)*
