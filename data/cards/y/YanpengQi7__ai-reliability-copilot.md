# YanpengQi7/ai-reliability-copilot

⭐ 74 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/YanpengQi7/ai-reliability-copilot) · [官网](https://ai-reliability-copilot.vercel.app) · 个人维护 · 中文 README

**给 on-call 的故障诊断助手：贴入告警返回带引用的诊断**

面向生产事故响应的辅助工具：用户贴入告警后，只读 agent 采集指标、日志、部署与 runbook 数据，输出带证据引用的可能原因、严重度、缓解与回滚步骤及复盘草稿；引用未通过自动检查时诊断会被修正或拒发。提供 Web 界面、CLI 与 MCP server 三种使用方式，接入 Prometheus/Loki 遥测，评测方法与已知局限在 README 中公开。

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

- 只读 agent 采集指标/日志/部署/runbook 并输出带引用的诊断、缓解步骤与复盘草稿
- 支持 Web、CLI（零依赖单文件）与 MCP server 三种使用入口
- 通过盲评、多次重复的 LLM 评测公布结果，并披露同族评审偏差约 5%
- 证据发送前对凭据模式做脱敏，失败查询记入 trace

## 适用场景

- on-call 收到 Datadog/PagerDuty 告警后快速获得带出处的初步诊断
- 在终端中管道输入告警 JSON 生成结构化分析
- 为 vLLM 等服务接入 Prometheus/Loki 做自定义事故排查
- 通过 MCP 客户端复用事故数据与知识库检索工具

## 场景标签

 · 领域:DevOps/事故响应

## 证据(README 行号)

> L3: **Paste a production alert. Get a diagnosis where every factual claim links to its evidence.**
> L8: A read-only agent collects metrics, logs, deploys and runbooks. It returns likely causes, a severity, mitigations wi
> L49: To investigate your own incidents, run `cp .env.local.example .env.local`, add a `DEEPSEEK_API_KEY` and restart. To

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3b6f0dae8abc` · [字段定义](../../DATASET.md)*
