# Himalayas-App/himalayas-mcp

⭐ 23 · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Himalayas-App/himalayas-mcp) · [官网](https://himalayas.app/mcp) · 组织维护

**让 Claude/ChatGPT 等 AI 客户端实时搜索与发布远程职位的 MCP 服务器**

Himalayas 提供的托管 MCP 服务器（Streamable HTTP），将 AI 客户端连接到其远程职位市场，共 78 个工具：12 个公开工具（职位搜索、薪资基准、远程工作统计等）无需账号，46 个求职者工具（简历/求职信生成、申请追踪、收件箱回复）和 20 个雇主工具（发布职位、搜索候选人、管理公司资料）需通过 OAuth 2.1 + PKCE 登录。职位发布免费、审核后上线，付费附加项返回 Stripe 结账链接；旧 SSE 端点已停用返回 410。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 78 个工具覆盖求职者与雇主双方工作流，公开工具无需账号与 API key
- OAuth 2.1 + PKCE 浏览器登录，支持自动刷新 token 与作用域授权
- 提供 Claude Desktop/Code、ChatGPT、Cursor、VS Code、Windsurf、Gemini CLI 等多客户端接入配置
- 本地 stdio 客户端可用 @himalayas/mcp 包作桥接（需 Node.js 20.18+）

## 适用场景

- 在 AI 助手里按条件搜索远程职位并生成简历与求职信
- 通过对话追踪和管理自己的职位申请进度
- 雇主用自然语言发布远程职位并搜索候选人

## 场景标签

 · 领域:招聘/远程职位

## 证据(README 行号)

> L7: The Himalayas MCP server connects AI assistants to the Himalayas remote jobs marketplace in real time. Its catalog i
> L78: …（5 行代码略）

## 星数曲线

```mermaid
xychart-beta
    title "Himalayas-App/himalayas-mcp 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-20", "2026-12-25"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-26 21 → 2026-12-25 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `acf0c721a734` · [字段定义](../../DATASET.md)*
