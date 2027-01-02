# ddfhfgx888/lunaris

⭐ 3 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ddfhfgx888/lunaris) · [官网](https://www.lunariscloud.com) · 个人维护 · 中文 README

**开源自托管 AI 工作台与商用 SaaS 平台，含计费与多端客户端**

以 Golang 后端加多端客户端（Web/Windows/macOS/Android/CLI）组成的自托管 AI 平台：内置多协议 AI 网关（OpenAI/Gemini/Anthropic/Vertex/Azure/Bedrock 等原生适配）、按意图槽位的混合路由与故障转移、本地与云端 coding agent（含 MCP 与 Docker 沙箱）。商业化侧提供多租户团队、订阅套餐、Stripe/Epay 支付、单位经济效益盈利分析与 AI+人工客服工单；可一键关闭计费用于私有部署。采用 Apache-2.0 许可，允许白标商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议原生网关适配（OpenAI/Responses、Gemini、Anthropic、Vertex、Azure、Bedrock）与 modelcaps.json 能力表
- auto 混合路由：fast/standard/strong/code/vision 五槽位规则路由与计划感知故障转移
- 本地桌面 coding agent + stdio MCP + 跨设备远程控制，云端 Docker 沙箱与出站防火墙
- 订阅盈利分析：摊销收入对比上游成本，自动标记亏损用户

## 适用场景

- 自托管一套面向用户的多端 AI 工作台
- 搭建带订阅、支付与配额的白标 AI SaaS 站点
- 团队内部部署时关闭计费，用多租户与共享知识库协作
- 通过管理台监控收入、上游成本与模型通道

## 场景标签

`编码 Agent` `模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L120: ### 2. Multi-Protocol AI Gateway & Smart Routing
> L121: - **Native Protocol Adapters** (encrypted keys, SSRF protection via `netguard`, unified billing & error mapping — 
> L130: - **Hybrid Mode (`auto`)**: Zero-token-overhead rule-based routing across `fast`, `standard`, `strong`, `code`, an

## 星数曲线

```mermaid
xychart-beta
    title "ddfhfgx888/lunaris 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0d4c4700cc56` · [字段定义](../../DATASET.md)*
