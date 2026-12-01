# Cygnux-Labs/Tracekit

⭐ 977 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Cygnux-Labs/Tracekit) · [官网](https://cygnuxlabs.com/tracekit) · 组织维护

**为 AI agent 工具调用提供防篡改审计与策略门控的库**

Tracekit 在 agent 的工具调用路径中前置拦截每次调用，按策略允许、拒绝或转人工审批（审批绑定精确参数且一次有效）。每次调用、决策与结果由 agent 进程无法触及的 signer 签名写入哈希链日志，形成防篡改记录；每次运行导出为 .tkb 文件，任何人可离线（含浏览器）验证，篡改处定位到具体事件。架构参照 Certificate Transparency，由独立 witness 联签。以 Python 包（pip/uvx）与 TypeScript SDK（npm）提供，兼容 42 个 agent 框架与编码代理，MIT 许可，自托管运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用前置策略门控：allow/deny/人工审批，审批绑定精确参数一次有效
- agent 不可触及的 signer 签名哈希链，篡改验证时定位到具体事件
- 导出 .tkb 文件支持离线验证，浏览器页面即可核验
- 兼容 Claude Code、LangChain/LangGraph、OpenAI Agents SDK 等 42 个框架

## 适用场景

- 编码代理自动运行后核查其执行了哪些命令与改动
- 生产环境拦截 agent 的危险调用并留审批记录
- 企业安全审查中向客户交付可自验的运行证据
- 审计/GRC 人员自查 AI 行为记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L36: Tracekit sits in the tool-call path, the way a flight recorder sits in a plane:
> L130: `tracekit.instrument()` starts a dev signer (or reuses the running one) and gates and records every tool and model
> L135:  Works with Claude Code, Codex CLI, Cursor and Gemini CLI; the Python and TypeScript SDKs; the OpenAI Agents SDK, 

## 星数曲线

```mermaid
xychart-beta
    title "Cygnux-Labs/Tracekit 星数(近 25 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 68 --> 1059
    line [353, 355, 357, 358, 359, 150, 603, 605, 646, 687, 726, 727, 728, 772, 734, 760, 799, 841, 837, 914, 917, 921, 932, 977, 977]
```

2026-10-29 353 → 2026-12-01 977（+624）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `62848408b332` · [字段定义](../../DATASET.md)*
