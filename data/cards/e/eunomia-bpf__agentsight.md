# eunomia-bpf/agentsight

⭐ 820 · C · MIT · 推送 2026-12-04 · [GitHub](https://github.com/eunomia-bpf/agentsight) · [官网](https://eunomia.dev/agentsight/) · 组织维护 · 中文 README

**给 AI Agent 做 eBPF 系统级监控的可观测性工具**

AgentSight 是一款本地优先的类 top/strace 观测工具，通过 eBPF 与 TLS 流量追踪将提示词、模型调用、工具决策与其在机器上的真实效果关联起来，无需 SDK、代理或厂商集成，可观测闭源 CLI agent。提供实时会话视图、语义火焰图、会话回放可视化、SQLite 会话存储与结构化查询，支持将 LLM 调用导出为 OpenTelemetry GenAI spans。Linux eBPF 深度采集需内核 4.1+（推荐 5.0+）与 sudo，无权限时回退到进程快照与会话文件读取。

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

- 基于 eBPF 的内核级事件采集，不依赖 SDK、代理或厂商集成
- 实时 top 视图与会话回放（GIF/HTML）可视化
- 支持 Claude Code、Codex、Gemini CLI 等多种 agent 的自动发现与记录
- 导出 OpenTelemetry GenAI 兼容遥测，评估报告 CPU 开销低于 3%

## 适用场景

- 排查 agent 运行失败、卡顿或异常行为时的系统级取证
- 分析 token 与资源消耗，定位慢步骤和重试循环
- 审计 agent 的文件改动与网络请求等安全敏感行为

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: # AgentSight: System-wide AI agent profiling and monitoring with eBPF
> L12: AgentSight is a local-first `top`/`strace`-like observability tool for AI agents. It connects prompts, model calls,
> L18: - **Use it with your existing agents.** Run AgentSight around Claude Code, Codex, Gemini CLI, OpenCode, OpenClaw, o

## 星数曲线

```mermaid
xychart-beta
    title "eunomia-bpf/agentsight 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 773 --> 824
    line [777, 780, 781, 786, 787, 790, 791, 792, 795, 796, 800, 801, 802, 803, 805, 807, 809, 811, 812, 815, 816, 818, 820, 820]
```

2026-11-08 777 → 2026-12-08 820（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2c272761130d` · [字段定义](../../DATASET.md)*
