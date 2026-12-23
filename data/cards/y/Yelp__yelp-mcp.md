# Yelp/yelp-mcp

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Yelp/yelp-mcp) · [官网](https://business.yelp.com/data/products/fusion-ai/) · 组织维护

**面向 MCP 客户端的 Yelp 数据工具服务器**

Yelp 官方提供的 MCP 服务器，对外暴露一个 yelp_agent 工具，通过 Yelp Fusion AI API 将自然语言的本地商户查询（搜索、详情、比较、行程规划、餐厅预订）转换为回答与结构化商户数据，支持基于 chat_id 的多轮对话与经纬度定位参数。服务器支持 stdio、streamable-http、sse 三种传输协议，带 Host/Origin 校验的 DNS rebinding 防护，不认证客户端，需 Yelp Fusion API key（免费试用制，预订功能需联系开通）。通过 uv 管理依赖，可容器化运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 yelp_agent 工具：自然语言查询返回回答与结构化商户数据
- 支持 chat_id 多轮对话与经纬度定位搜索
- 三种传输协议：stdio、streamable-http、sse
- 内置 Host/Origin 校验以防 DNS rebinding 攻击

## 适用场景

- 在 Claude/Cursor/VS Code 等 MCP 客户端里用自然语言查找本地商户
- 为 agent 应用接入 Yelp 商户数据查询能力
- 通过对话流程探索餐厅空位并预订

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: * **yelp_agent**: Designed for agent-to-agent communication. This tool handles natural language requests about loca
> L61: This repository is designed to be run as a Model Context Protocol server. You will need an MCP client (like compati

## 星数曲线

```mermaid
xychart-beta
    title "Yelp/yelp-mcp 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-23"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-24 29 → 2026-12-23 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eab44a073298` · [字段定义](../../DATASET.md)*
