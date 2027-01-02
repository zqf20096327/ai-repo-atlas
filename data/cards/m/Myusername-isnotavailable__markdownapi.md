# Myusername-isnotavailable/markdownapi

⭐ 16 · JavaScript · 推送 2027-01-01 · [GitHub](https://github.com/Myusername-isnotavailable/markdownapi) · 个人维护

**把网页转成干净 Markdown 的 API：供 LLM/RAG 流水线取料**

使用 Mozilla Readability 与 Turndown 将公开 HTML 页面转换为干净 Markdown，面向 LLM 流水线与 RAG 场景。提供三种运行方式：本地 CLI/技能包（SKILL.md，单次处理一个公开 URL）、stdio 协议的本地 MCP 服务器（供 MCP 客户端调用 convert_url_to_markdown 工具）、自托管的 Express REST 服务（含 API key 配额、x402 USDC 链上校验与 BTC 订单支付验证）。限制：不做 JS 渲染，不支持登录、验证码或付费墙绕过；15 秒超时与 10 MB HTML 上限；拒绝本地/内网地址。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种运行方式：本地 CLI/SKILL.md、stdio MCP 服务器、自托管 Express API
- MCP 工具 convert_url_to_markdown 可接入支持 stdio 的 MCP 客户端
- 自托管 API 含 SSRF 防护、API key 配额、x402 USDC 与 BTC 链上支付验证
- 拒绝内网地址与嵌入凭据，15 秒超时、10 MB HTML 上限

## 适用场景

- 为 RAG 检索管线批量抓取公开网页并转成 Markdown
- 在 MCP 客户端里调用工具把 URL 内容转成模型可读格式
- 自托管一个带配额与付费验证的网页转 Markdown 服务

## 场景标签

`网页抓取` `RAG` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L3: MarkdownAPI turns readable public HTML into clean Markdown using Mozilla Readability and Turndown.
> L7: 2. **Local MCP Server** (`npm run mcp`) — stdio MCP server exposing `convert_url_to_markdown` to Claude Code, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "Myusername-isnotavailable/markdownapi 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 17
    line [11, 14, 15, 16, 16]
```

2026-12-26 11 → 2027-01-02 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0f7c0373cf34` · [字段定义](../../DATASET.md)*
