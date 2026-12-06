# BaaRai/ARTEX

⭐ 32,803 · Go · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/BaaRai/ARTEX) · 个人维护

**自托管多智能体自动化渗透测试平台，产出带证据的发现**

ARTEX 是一个自托管、LLM 驱动的渗透测试平台：planner 将目标拆解为 intent，worker 调用真实工具执行，结果写回资产图与探索图两张关联图。每条发现可绑定捕获的 HTTP 请求/响应作为证据，所有自主动作经 scope 规则、人工审批门与预算控制。单个 Go 二进制内嵌 Next.js UI，依赖 PostgreSQL，通过 Docker Compose 三条命令启动；支持 Anthropic/OpenAI 兼容端点或本地 Ollama，并可配置多 provider worker 轮换与故障转移。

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

- 资产图+探索图双图架构，锚点关联支撑覆盖度图
- 记录型 MITM 代理与浏览器扩展将发现绑定到真实请求/响应
- 人工审批门、argv 前缀规则、token/回合预算等自治约束
- 多 LLM provider worker 轮换（A/B 轮转、故障转移、排除跳过）

## 适用场景

- 对授权目标执行自动化渗透测试并留存可复核证据
- bug bounty 场景下管理资产覆盖与漏洞复测
- 需要人工审批关键工具调用的团队化安全测试

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L20: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L34: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,
> L46: docker compose up -d --build    # builds from this checkout, starts PostgreSQL

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 11635 --> 34727
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252, 30746, 32172, 32803]
```

2026-11-21 13,559 → 2026-12-06 32,803（+19,244）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `39d9f2605ea6` · [字段定义](../../DATASET.md)*
