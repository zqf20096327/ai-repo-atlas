# YanpengQi7/ai-reliability-copilot

⭐ 74 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/YanpengQi7/ai-reliability-copilot) · [官网](https://ai-reliability-copilot.vercel.app) · 个人维护 · 中文 README

**给 on-call/SRE 的取证式事故诊断副驾：输出带引用的处置报告**

面向生产事故响应的应用：粘贴告警后，只读 agent 采集指标、日志、部署历史与 runbook，生成包含严重度判定、3–5 条带引用的根因假设、带回滚方案的缓解步骤、复盘草稿与后续事项的 9 段结构化报告。默认用内置 fixture 数据，自托管可接 Prometheus/Loki，部署历史尚未接实时源。提供 Web（Next.js）、CLI 与 MCP 三种入口，导出为 Markdown/JSON，凭证模式在浏览器端先脱敏再送模型。提示词改动用 5 场景×双语×3 次重复的 LLM 评审回归度量。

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

- 只读采集证据，事实性声明须引用已记录证据，报告保留矛盾/缺失引用标记
- 9 段输出 schema 由 Zod 强约束，含 SEV1/2/3 严重度规则与逐步回滚要求
- 浏览器端凭证检测与脱敏，导出默认排除证据原文
- 重复实验评测：3 次重复显示提示词版本间差异在噪声范围内

## 适用场景

- 值班时粘贴告警，快速获得带证据引用的诊断与缓解步骤
- 自托管后连接自有 Prometheus/Loki 做真实事故排查
- 导入本地日志/告警文件（最多 5 个）做离线证据分析
- 回放保存的 agent 运行并对比提示词版本效果

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Paste an alert. A read-only agent gathers evidence, then returns a cited diagnosis, a severity call, mitigations wit
> L17: Give it an incident, alert, logs, metrics, or on-call notes. It produces a structured response with severity, ranke

## 星数曲线

```mermaid
xychart-beta
    title "YanpengQi7/ai-reliability-copilot 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-13", "2026-12-16", "2026-12-22"]
    y-axis "stars" 73 --> 83
    line [81, 82, 74, 74]
```

2026-11-23 81 → 2026-12-22 74（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ff906c823c2c` · [字段定义](../../DATASET.md)*
