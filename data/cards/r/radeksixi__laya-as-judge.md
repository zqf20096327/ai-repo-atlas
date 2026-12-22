# radeksixi/laya-as-judge

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/radeksixi/laya-as-judge) · [官网](https://pypi.org/project/laya-as-judge/) · 个人维护

**给受监管企业 AI Agent 的零输出 token 本地决策/评审/网关路由引擎**

Apache-2.0 的本地控制平面，围绕零输出 token 的 ActionGate 核心（COMMIT/FALLBACK/ABSTAIN/BLOCK）提供多协议决策 API（OpenAI/Jev/Gemini wire 格式）、校准评审器（faithfulness/safety/pairwise 等rubric，带 swap 去偏与 PPI++ 置信区间）、模型与 MCP 工具路由、fail-closed 防火墙与 HMAC 审计日志。支持 6–24 GB GPU 或 CPU 模拟器，提供 Python pip 包、TypeScript SDK、Docker/Helm 与 Envoy/Kong sidecar。面向需要在本地/VPC 内运行决策与评审的开发者和企业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0 输出 token 的多协议决策 API（OpenAI/Jev/Gemini 兼容 wire 格式）
- 内置校准评审 rubric：faithfulness、safety、pairwise 等，支持 swap 去偏与 PPI++ 置信区间
- LinUCB 模型路由与 3 阶段 MCP ToolRouter（500+ 工具）及 A2A Agent Card 路由
- fail-closed ActionGate 防火墙：NFKC 反欺骗、McpSchemaPinGuard、HMAC 审计日志

## 适用场景

- 在本地/VPC 内替代云端决策 API，做合规企业 AI Agent 的判定层
- 为 LLM 评测提供低成本、可校准的本地评审器
- 管理大量 MCP 工具的路由与安全拦截
- 通过 Envoy/Kong sidecar 在网关层做 fail-closed 控制

## 场景标签

`模型网关` `模型评测` `网络安全` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L9: **The Air-Gapped Governed Decision, Judge & Gateway Routing Control Plane** — one Apache-2.0 engine built over a **z
> L19: - **3. Calibrated Gateway Routing (LLMs, 500+ MCP Tools & A2A Agents):** Pareto + online **`LinUCBBandit`** + **`Pr
> L21: - **5. Drop-In APIs, Infra Sidecars & Ecosystem Integrations:** Air-gapped drop-ins for OpenAI `/v1/moderations` (1

## 星数曲线

```mermaid
xychart-beta
    title "radeksixi/laya-as-judge 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `648f2b7cd6b8` · [字段定义](../../DATASET.md)*
