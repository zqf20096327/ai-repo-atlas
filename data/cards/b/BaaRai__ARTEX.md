# BaaRai/ARTEX

⭐ 35,814 · Go · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/BaaRai/ARTEX) · 组织维护

**自托管的 LLM 多智能体自动化渗透测试平台**

面向安全测试场景的自托管平台：planner 将目标拆解为意图，worker 调用真实工具执行，结果写回资产图与探索图两张关联图谱。每个发现绑定捕获的 HTTP 请求/响应作为证据，所有自主行动经过范围规则、审批门与预算控制。单 Go 二进制内嵌 Next.js UI，需 PostgreSQL，通过 Docker Compose 三命令部署，支持配置 Anthropic/OpenAI 兼容端点或本地 Ollama。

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

- planner/worker 双图架构：资产图与探索图由锚点关联，支撑资产测试覆盖率计算
- 录制式 MITM 代理与浏览器扩展捕获真实流量，发现绑定到具体请求/响应证据
- 多 LLM worker 轮换：意图按配置链在多个提供商间分配并支持故障转移
- 人在环审批、argv 前缀规则、范围/拒绝门与 token 预算等自主性约束机制

## 适用场景

- 对授权目标执行自动化渗透测试并留存可核查证据
- 管理 bug bounty 资产图谱并跟踪测试覆盖情况
- 对漏洞发现执行自动复测，确认是否已修复

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L21: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L27: - **It explores, it doesn't chat.** Goal decomposition, intent dispatch, worker execution and
> L35: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 11334 --> 38039
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252, 30746, 32172, 32803, 33389, 34253, 35814, 35814]
```

2026-11-21 13,559 → 2026-12-11 35,814（+22,255）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bb001b702542` · [字段定义](../../DATASET.md)*
