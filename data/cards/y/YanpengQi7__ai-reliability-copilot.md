# YanpengQi7/ai-reliability-copilot

⭐ 74 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/YanpengQi7/ai-reliability-copilot) · [官网](https://ai-reliability-copilot.vercel.app) · 个人维护 · 中文 README

**给 on-call 工程师：粘贴告警，生成带证据引用的事故诊断**

面向生产事故响应的只读 agent：粘贴告警后收集指标、日志、部署与 runbook，返回疑似原因、严重级别、含回滚步骤的缓解措施与事后复盘草稿，每条事实声明链接到证据；引用未通过自动检查时诊断会被更正或扣留。提供 Web（Next.js）、CLI（sre 命令）与两种 MCP server 三种形态，可通过配置读取 Prometheus 与 Loki 实时遥测，并用盲评、重复的 LLM 评测报告结果与局限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 诊断中每条声明附带证据引用，并有引用存在性与数值匹配的自动检查
- 只读 agent：模型只能从配置的指标列表选择、只能提交字面搜索文本，不生成 PromQL/LogQL
- 支持 Web、CLI 与 MCP 客户端三种使用方式，模型可切换 DeepSeek/OpenAI/Anthropic/Ollama
- 用真实 vLLM 服务器故障与模拟故障做盲评评测，并在 README 公布局限与负结果

## 适用场景

- on-call 时粘贴 Datadog/PagerDuty 告警快速获得带出处的初步诊断
- 连接 Prometheus/Loki 对自建服务做只读事故调查
- 通过 MCP 让 Claude Code 直接读取本地指标与日志
- 积累事故存档与知识库供相似事故检索

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: **Paste a production alert. Get a diagnosis where every factual claim links to its evidence.**
> L10: A read-only agent collects metrics, logs, deploys and runbooks. It returns likely causes, a severity, mitigations w

## 星数曲线

```mermaid
xychart-beta
    title "YanpengQi7/ai-reliability-copilot 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-16", "2026-12-25"]
    y-axis "stars" 73 --> 83
    line [81, 82, 74, 74]
```

2026-11-26 81 → 2026-12-25 74（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4d1bf5b52dc6` · [字段定义](../../DATASET.md)*
