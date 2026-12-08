# BaaRai/ARTEX

⭐ 33,389 · Go · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/BaaRai/ARTEX) · 组织维护

**自托管的多 Agent 自主渗透测试平台，附证据链**

ARTEX 是一个自托管、LLM 驱动的渗透测试平台：规划器将目标拆分为意图，Worker 使用真实工具执行，结果写回资产图与探索图两张关联图。每条发现可绑定捕获的 HTTP 请求/响应作为证据，所有自主动作经过范围规则、人工审批门与预算控制。以 Go 单二进制（内嵌 Next.js UI）加 PostgreSQL 部署，支持 Anthropic/OpenAI 兼容端点或本地 Ollama，提供 Docker 三命令安装，另有脚本、二进制与源码安装路径。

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

- 双图架构：共享资产图 + 每任务探索图，锚点关联
- MITM 录制代理与浏览器扩展捕获真实流量作为证据
- 人工审批门、范围/拒绝规则、token 与回合预算等制动机制
- 多 LLM Worker 轮换与故障切换配置

## 适用场景

- 对授权范围内的目标执行自动化渗透测试并留存证据
- 漏洞复测：retester agent 重跑发现并记录可复现性
- 以人工审批模式控制 Agent 的每次工具调用
- 自托管环境下接本地 Ollama 等自有模型端点

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: Self-hosted multi-agent offensive security. A planner explores, workers run real tools,
> L20: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L34: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 11576 --> 35372
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252, 30746, 32172, 32803, 33389, 33389]
```

2026-11-21 13,559 → 2026-12-08 33,389（+19,830）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c2d1a9af7854` · [字段定义](../../DATASET.md)*
