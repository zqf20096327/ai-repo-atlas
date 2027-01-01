# eunomia-bpf/agentsight

⭐ 849 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/eunomia-bpf/agentsight) · [官网](https://eunomia.dev/agentsight/) · 组织维护 · 中文 README

**面向 AI Agent 的系统级 eBPF 可观测性工具**

以 top/strace 风格运行的本地优先观测工具：通过 eBPF 探针与 SSL/TLS 调用处流量追踪，监控 Agent 的会话、进程、模型与工具调用、文件和网络活动，并将 LLM 流量与进程执行、文件访问关联起来。无需 SDK、代理或厂商集成，可观测闭源 CLI Agent。提供实时 top 视图、会话回放 GIF/HTML、语义火焰图、SQLite 会话查询、Web 仪表盘与 OpenTelemetry 导出。Linux eBPF 功能需 root；无 sudo 时回退到会话文件与进程快照。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 SDK 接入：eBPF + TLS 追踪观测现有二进制与 CLI Agent
- 支持 Claude Code、Gemini CLI、Kimi Code、Grok Build 等开箱即用
- 会话保存为 SQLite，提供 report 结构化查询与 Web 仪表盘
- 可导出 OpenTelemetry GenAI (gen_ai.*) spans

## 适用场景

- 排查 Agent 运行失败、卡住或行为异常时查看系统级真实行为
- 分析时间、token 与资源消耗在哪些步骤
- 审计 Agent 的数据外发与安全敏感文件变更
- 为闭源 CLI Agent 生成符合 GenAI 语义约定的遥测数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L12: AgentSight is a local-first `top`/`strace`-like observability tool for AI agents. It connects prompts, model calls,
> L20: No SDK, no proxy, no vendor integration. AgentSight observes with eBPF and TLS traffic tracing, so it works even wh
> L53: AgentSight focuses on the layer those tools often miss: what the agent actually does at the system boundary. It obs

## 星数曲线

```mermaid
xychart-beta
    title "eunomia-bpf/agentsight 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 809 --> 852
    line [812, 815, 816, 818, 820, 822, 824, 827, 829, 831, 834, 837, 838, 840, 841, 843, 844, 848, 849, 849]
```

2026-12-03 812 → 2027-01-01 849（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `86b8d44dd59e` · [字段定义](../../DATASET.md)*
