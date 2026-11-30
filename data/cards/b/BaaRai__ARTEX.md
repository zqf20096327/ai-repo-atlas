# BaaRai/ARTEX

⭐ 25,654 · Go · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/BaaRai/ARTEX) · 个人维护

**自托管多 Agent 渗透测试平台：产出带证据的发现**

ARTEX 是一个自托管、模型无关的 LLM 驱动渗透测试平台：planner 将目标拆解为 intent，worker 用真实工具执行并写回资产图与探索图两张关联图，发现可绑定捕获的 HTTP 请求/响应作为证据。自治动作经 scope 规则、人工审批门、argv 前缀规则与 token/轮次预算约束。单 Go 二进制内嵌 Next.js UI，依赖 PostgreSQL，支持 Anthropic/OpenAI 兼容端点与本地 Ollama，Docker 三命令部署，发布镜像支持 amd64/arm64。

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

- 双图架构：共享资产图 + 每任务探索图，anchor 关联二者
- 记录型 MITM 代理与浏览器扩展捕获流量，证据绑定到具体请求/响应
- 人工审批门、scope/deny 门、token 与轮次预算等自治控制机制
- 多 LLM profile 的 worker 轮换与故障切换配置

## 适用场景

- 对授权范围内的目标执行自动化渗透测试并留存证据链
- 漏洞发现的复测：retester agent 记录仍可复现/已修复/无法确认
- bug bounty 项目中的资产覆盖与测试进度追踪
- 需要人工审批关键工具调用的红队作业流程

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L20: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L34: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,
> L35:  your own Anthropic/OpenAI-compatible endpoint, or a local Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 12350 --> 26863
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654]
```

2026-11-21 13,559 → 2026-11-30 25,654（+12,095）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `56d5c08e5c48` · [字段定义](../../DATASET.md)*
