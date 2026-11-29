# dunetrace/dunetrace

⭐ 72 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/dunetrace/dunetrace) · [官网](https://dunetrace.com/) · 个人维护

**AI Agent 运行时可靠性层：检测并阻止运行中的故障**

面向 AI Agent 的运行时可靠性监控平台，提供 37 个零 LLM 结构化检测器（工具循环、重试风暴、内存投毒、委托环等）、运行时策略拦截（停止/切换模型/升级）、根因分析与一键修复（自动策略或草稿 PR）。以 Python/TypeScript SDK 接入，自动插桩 LLM 调用与 HTTP 调用；服务端经 docker compose 在本地运行，另提供 MCP server 供编码 Agent 查询故障。核心管线无需 LLM key，语义评估为可选开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个零 LLM、零配置检测器，33 个在请求路径内（单钩子 <500μs）
- 运行时策略可在动作执行前阻止/降级/升级
- 原生根因分析并支持自动应用策略或生成草稿 PR
- Python 与 TypeScript SDK，自动插桩 LLM 与 HTTP 调用

## 适用场景

- 生产环境中实时发现 Agent 的工具循环、静默截断等隐性故障
- 给多 Agent 系统设置运行时护栏与告警（Slack/PagerDuty）
- 排查 Agent 故障根因并自动生成修复 PR

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **Runtime reliability for AI agents. Structural and semantic detection, runtime prevention, native root cause, and o
> L20: **"is something breaking right now?"** with deterministic, zero-LLM checks on every run,
> L110: |2|**Structural Detection**|37 zero-LLM detectors (33 of them in-path, sub-500μs per hook), the always-on first li

## 星数曲线

```mermaid
xychart-beta
    title "dunetrace/dunetrace 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-29"]
    y-axis "stars" 67 --> 74
    line [68, 69, 68, 69, 70, 71, 73, 72, 72]
```

2026-10-27 68 → 2026-11-29 72（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0cf19fed6650` · [字段定义](../../DATASET.md)*
