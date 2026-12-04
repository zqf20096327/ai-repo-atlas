# BaaRai/ARTEX

⭐ 30,746 · Go · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/BaaRai/ARTEX) · 组织维护

**自托管多 Agent 自动渗透测试平台，产出带证据的发现**

ARTEX 是一个自托管的 LLM 驱动渗透测试平台：规划器将目标分解为意图，工作 Agent 调用真实工具执行，结果写回资产图与探索图两张关联图谱，每条发现绑定捕获的 HTTP 请求/响应作为证据。自主行为受范围规则、人工审批门、argv 前缀规则与 token/轮次预算约束。以 Go 单二进制加内嵌 Next.js UI 交付，依赖 PostgreSQL，通过 Docker Compose 三命令部署；支持配置多个 LLM profile 的 worker 轮换与故障转移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双图架构：资产图（目标知识）与探索图（测试进展）由 anchors 关联
- 录流 MITM 代理与浏览器扩展捕获真实流量，发现可绑定请求/响应证据
- 多 LLM worker 轮换：意图按 A/B 顺序分配到不同 provider，支持故障转移
- 人工审批门、scope/deny 规则、retester 复测 agent 与报告导出

## 适用场景

- 对授权范围内的目标运行自动化渗透测试并留存证据链
- 漏洞复测：用 retester agent 验证发现是否已修复
- 自托管环境接入自有 Anthropic/OpenAI 兼容端点或本地 Ollama

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: Self-hosted multi-agent offensive security. A planner explores, workers run real tools,
> L20: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L34: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 11841 --> 32464
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252, 30746]
```

2026-11-21 13,559 → 2026-12-04 30,746（+17,187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bd8055512d08` · [字段定义](../../DATASET.md)*
