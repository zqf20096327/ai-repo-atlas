# KuudoAI/amazon-ads-mcp

⭐ 81 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/KuudoAI/amazon-ads-mcp) · [官网](https://www.kuudo.com/features/amazon-ads-mcp/) · 组织维护

**给 MCP 客户端接入 Amazon Ads API 的服务器（711 个操作）**

Kuudo 开源的 Amazon Ads MCP 服务器，将 Amazon 广告 API 以 MCP 工具形式暴露给 Claude、ChatGPT、Cursor 等 MCP 客户端，覆盖 53 个服务共 711 个操作（Sponsored Products/Brands/Display/TV、Amazon DSP、Amazon Marketing Cloud），支持读写。设计上把错误响应做成可读的纠正提示（校验器、别名表、废弃形态表），减少 agent 的无效重试。可用 Docker 或 Python 3.10+ 自托管，也可由 Kuudo 托管或部署到用户自己的云账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 711 个 Amazon Ads API 操作、53 个服务，含读写工具
- NA/EU/FE 三区域端点自动路由
- 错误响应带纠正提示与别名/废弃形态表
- MIT 许可，可 Docker 或 Python 自托管

## 适用场景

- 通过 Claude 等客户端管理 Amazon 广告活动与预算
- 代理机构跨多客户账户统一管理广告
- 接入营销自动化平台调用 Amazon Ads API
- 自托管在自有云账户中运行广告数据查询

## 场景标签

 · 领域:广告技术/LLM 基础设施

## 证据(README 行号)

> L13: > **Kuudo's Amazon Ads MCP server gives Claude, ChatGPT, Cursor and any MCP client 711 Amazon Ads API operations ac
> L54: ## What Are MCP Tools?
> L151: **Prerequisites:** Docker (recommended), Python 3.10+ if you run from source, and Amazon Ads API access (your own 

## 星数曲线

```mermaid
xychart-beta
    title "KuudoAI/amazon-ads-mcp 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-21"]
    y-axis "stars" 74 --> 82
    line [75, 76, 77, 78, 79, 81, 81]
```

2026-11-22 75 → 2026-12-21 81（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `20cb1ad5b85b` · [字段定义](../../DATASET.md)*
