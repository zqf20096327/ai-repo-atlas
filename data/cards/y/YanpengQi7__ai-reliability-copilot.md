# YanpengQi7/ai-reliability-copilot

⭐ 74 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/YanpengQi7/ai-reliability-copilot) · [官网](https://ai-reliability-copilot.vercel.app) · 个人维护

**给 on-call 工程师的事件诊断助手：每条结论附带证据引用**

面向生产事故响应的 AI 副驾驶：用户粘贴告警后，只读 agent 收集 metrics、logs、部署记录与 runbook，返回带引用的可能原因、严重度、含回滚步骤的缓解措施和事后复盘草稿；代码自动核验引用记录是否存在且数字匹配，核验失败则修正或不输出诊断。提供 Web（Next.js）、CLI（sre 命令）与两个 MCP 服务器三种入口；自定义调查可接 Prometheus/Loki，模型 key 默认用 DeepSeek，也可换 OpenAI、Anthropic 或本地 Ollama。README 明示未在真实事故中验证过，评测样本较小。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用核验机制：cited records 存在性与数字匹配检查，失败则修正或拒绝输出
- 三种使用入口：Web 界面、sre CLI、两个 MCP 服务器（本地遥测与事件数据）
- 可接入 Prometheus 指标与 Loki 日志，凭据模式在送至模型前脱敏
- 用盲评、多次重复的 LLM 评测公开测量效果与评审偏置

## 适用场景

- 值班时粘贴 Datadog/PagerDuty 告警快速获得带出处的诊断
- 给 Claude Code 等 MCP 客户端接入自建 metrics/logs 查询工具
- 对 vLLM 服务卡死等故障做根因排查
- 生成事故复盘草稿并归档到知识库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Paste a production alert. Get a diagnosis where every factual claim links to its evidence.**
> L10: A read-only agent collects metrics, logs, deploys and runbooks. It returns likely causes, a severity, mitigations w
> L53: To investigate your own incidents, run `cp .env.local.example .env.local`, add a `DEEPSEEK_API_KEY` and restart. To

## 星数曲线

```mermaid
xychart-beta
    title "YanpengQi7/ai-reliability-copilot 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2027-01-01"]
    y-axis "stars" 73 --> 83
    line [81, 82, 74, 74]
```

2026-12-03 81 → 2027-01-01 74（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d5c466bbb34d` · [字段定义](../../DATASET.md)*
