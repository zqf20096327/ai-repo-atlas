# hrygo/inferbench

⭐ 15 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hrygo/inferbench) · 个人维护 · 中文 README

**分布式 LLM 推理压测编排与离线分析平台，供工程师与 AI Agent 使用**

面向分布式大模型推理的压测编排、拓扑观测与离线评测平台，由 Control Plane、Node Agent、loadgen 与离线分析组成。提供 8 视图 Web 控制台、CLI 与 11 个 Agent Skills（111 个工具接口），三种入口能力对齐。核心机制包括双模四引擎发压并统一归一化指标、多臂 A/B/N 对照实验、自动解析 SGLang/vLLM/MindIE 并行拓扑、全栈硬件遥测与 HBM 熔断、脱敏分析包入隔离证据仓、x86_64/aarch64 自包含离线交付与免 SSH OTA。部署形态覆盖 systemd/进程/容器/K8s，Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模×四引擎压测，统一输出 TTFT/TPOT 分位、Goodput、吞吐等指标
- 多臂 A/B/N 对照实验全流程，含 Gate-0 Preflight、切臂门禁与幂等采纳
- 自动发现 SGLang/vLLM/MindIE 的 TP/PP/DP/EP 与 PD 拓扑并做路由
- 11 个 Agent Skills 经 HTTP 端点分发，Claude Code/Codex/Cursor 可零本地 CLI 接入

## 适用场景

- 内网环境下对多节点推理集群做可复现压测与调优
- 对不同推理框架/参数版本跑多臂对照实验并做采纳决策
- 在断网内网交付推理评测能力并批量升级 Agent
- 结合硬件遥测与质量评测排查性能与质量退化根因

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  面向分布式大模型推理的自动化压测编排 · 拓扑观测 · 离线评测平台
> L6:  同一套能力同时提供 8 视图 Web 控制台 、 CLI 与 11 个 Agent Skills（111 个工具接口） ，让工程师与 AI Agent 都能安全、可复现地完成推理调优闭环。
> L63: |**发压引擎**|`httpx`（内置异步 SSE，基于 `httpx2`）、`evalscope`、`sglang_bench`、`vllm_bench`|

## 星数曲线

```mermaid
xychart-beta
    title "hrygo/inferbench 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-31"]
    y-axis "stars" 11 --> 16
    line [12, 15, 15]
```

2026-12-23 12 → 2026-12-31 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `634edba20406` · [字段定义](../../DATASET.md)*
