# BaaRai/ARTEX

⭐ 52,604 · Go · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/BaaRai/ARTEX) · 个人维护

**自托管多 Agent LLM 渗透测试平台，为安全团队提供带证据的自主测试**

ARTEX 是自托管的 LLM 驱动渗透测试平台：planner 将目标拆解为 intents，worker 调用真实工具执行并写回资产图与探索图两张关联图，每条发现绑定捕获的请求/响应作为证据。自主行为经 scope 规则、审批门、token/turn 预算与噪声治理约束。以单个 Go 二进制内嵌 Next.js UI 提供，依赖 PostgreSQL，LLM 端点可用 Anthropic/OpenAI 兼容接口或本地 Ollama，支持多 provider worker 轮换与故障转移，面向渗透测试与漏洞赏金场景。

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

- 双图架构：资产图与按任务的探索图经 anchors 关联，形成审计轨迹
- 发现绑定证据：MITM 记录代理与浏览器扩展捕获真实流量并关联到具体请求/响应
- 自主性控制：人工审批、argv-prefix 规则、scope/deny 门、token 与 turn 预算
- 多 provider worker 轮换与故障转移，支持本地 Ollama 端点

## 适用场景

- 对授权目标运行自主渗透测试并保留可审计证据
- 漏洞赏金项目中管理资产覆盖与测试进度
- 在自托管环境中通过本地或自选 LLM 端点执行多步攻击链

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L21: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L27: - **It explores, it doesn't chat.** Goal decomposition, intent dispatch, worker execution and
> L35: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 19149 --> 55645
    line [22190, 23469, 24536, 25654, 27159, 29252, 30746, 32172, 32803, 33389, 34253, 35814, 37080, 38323, 39462, 40541, 42175, 43177, 44888, 45957, 46657, 47461, 48676, 49670, 50659, 51528, 52604]
```

2026-11-27 22,190 → 2026-12-26 52,604（+30,414）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `eeb68cab7b59` · [字段定义](../../DATASET.md)*
