# cognizant-ai-labs/agentic-web

⭐ 126 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/cognizant-ai-labs/agentic-web) · [官网](https://worldwideagenticweb.org/) · 组织维护

**开放智能体 Web 规范与工具包：让网站可被任意 agent 访问**

由 Cognizant AI Labs 发起的开放智能体 Web 挑战赛仓库，提供智能体网站的最小可行规范：站点以 JSON 描述 agent 网络，在浏览器端运行时执行，用户自选 LLM 提供商与 API key，站点宿主不承担调用费用。agent 网络可通过 URL 相互引用与调用，支持 MCP 与 WebMCP 工具。配套 agentify-website 技能将现有网站改造为智能体网站，并附披萨店、民宿、港口游览三个互相调用的示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 JSON 配置描述 agent 网络，浏览器内执行、无服务端代码
- 用户自选 LLM 提供商与 key，宿主站点不支付调用费用
- agent 网络通过 URL 引用其他网络，经 allowed_peers 与确认卡控跨站调用
- agentify-website 技能指导编码 agent 改造任意网站

## 适用场景

- 把餐馆、民宿等业务网站改造成可对话、可下单的智能体网站
- 让多个网站的 agent 互相调用扩展能力
- 参加开放智能体 Web 黑客松构建互联站点

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L40: - Agent networks are described in **JSON**, a human-readable **configuration** format. Not code.
> L44: - Agent networks can reference other agent networks by URL, allowing them to call and interact with each other.
> L211: Build tools and infrastructure for the agentic web: what will simplify the creation, deployment,

## 星数曲线

```mermaid
xychart-beta
    title "cognizant-ai-labs/agentic-web 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 43 --> 133
    line [50, 51, 52, 53, 58, 61, 64, 68, 70, 73, 79, 80, 82, 85, 87, 90, 93, 96, 100, 108, 110, 112, 115, 123, 126, 126]
```

2026-12-03 50 → 2027-01-01 126（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `84d16e4990ba` · [字段定义](../../DATASET.md)*
