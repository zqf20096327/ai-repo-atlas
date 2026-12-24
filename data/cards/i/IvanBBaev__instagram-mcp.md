# IvanBBaev/instagram-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/IvanBBaev/instagram-mcp) · [官网](https://ivanbbaev.github.io/instagram-mcp/) · 个人维护

**MCP 服务器：让 LLM agent 通过官方 API 管理 Instagram 专业账户**

本地运行的 TypeScript Model Context Protocol 服务器，通过 Meta 官方 Graph API（graph.instagram.com / graph.facebook.com）暴露 Instagram 专业账户（Business/Creator）能力，提供 34 个工具，分属内容发布、媒体管理、评论审核、Insights 数据、发现和账户六个包。仅使用官方端点，不做抓取；媒体只接受公网 HTTPS URL。写入默认预览、显式 apply，删除类操作需额外开关，并有 JSONL 审计日志。凭据经内置 CLI 获取并写入本地 env 文件。0.8.0 的 CI 为离线测试，未对真实 Instagram 账户执行过工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 34 个 MCP 工具覆盖发布、媒体、评论、Insights、发现、账户
- 写入默认预览、显式 apply，删除类操作需 IG_ALLOW_DESTRUCTIVE 双重确认
- 内置 login/doctor/refresh 子命令管理约 60 天长效 token
- reader 等包配置可强制只读，工具按 profile 过滤

## 适用场景

- 让 Claude Desktop 等 MCP 客户端直接发布 Instagram 图片/Reels/Stories
- 用 agent 做评论审核与账号数据读取
- 通过工具包 profile 限制客户端可用的工具面

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: A locally-run, TypeScript Model Context Protocol
> L42: The server exposes an Instagram professional account through **34 MCP tools**
> L89: Register the server with an MCP client (Claude Desktop, VS Code Chat, the

## 星数曲线

```mermaid
xychart-beta
    title "IvanBBaev/instagram-mcp 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1bbcf9ae35fc` · [字段定义](../../DATASET.md)*
