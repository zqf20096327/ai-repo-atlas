# BerriAI/ai-gateway-bench

⭐ 28 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/BerriAI/ai-gateway-bench) · 组织维护

**评测 AI 网关开销的可复现基准工具集**

面向 AI 网关的可复现基准：测量网关在本地确定性 mock 上游之上叠加的延迟、内存与资源开销，消除供应商延迟与网络噪声。覆盖流式 TTFT、工具调用延迟、大上下文、并发尾延迟、密钥校验、故障转移、队头阻塞等场景，本地以 Python/Locust 脚本运行，另提供 Kubernetes 全功能车道（虚拟密钥、限流、日志、Prometheus 等）与真实模型场景，结果以提交的 CSV 与图表脚本落盘。面向需要评估网关性能的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过同一本地确定性 mock 上游扣除基线，量化网关自身开销
- 覆盖流式 TTFT、工具调用、大上下文、并发、故障转移等 7 类场景
- 提供 Kubernetes 全功能车道复现生产特性下的开销测量
- 所有图表由提交的 CSV 生成，数据可溯源且脚本不硬编码数值

## 适用场景

- 选型 AI 网关前测量各网关的延迟与资源开销
- 在负载下验证网关流式尾延迟与工具调用保真度
- 估算网关每百万请求的部署成本

## 场景标签

 · 领域:LLM 基础设施/性能评测

## 证据(README 行号)

> L3: A reproducible benchmark for **AI-gateway overhead**: the latency, memory, and resource cost a gateway adds on top o
> L71: ## Running it

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/ai-gateway-bench 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 28, 28]
```

2026-12-02 24 → 2027-01-01 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bfb877f25dee` · [字段定义](../../DATASET.md)*
