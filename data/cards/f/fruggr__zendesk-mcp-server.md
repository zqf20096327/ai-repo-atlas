# fruggr/zendesk-mcp-server

⭐ 16 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fruggr/zendesk-mcp-server) · [官网](https://www.fruggr.io) · 组织维护

**把 Zendesk 接入 MCP 客户端的工具服务器：检索、工单与文章管理**

一个 Model Context Protocol 服务器，为 MCP 客户端提供 Zendesk Support 与 Help Center 的工具面：语义检索知识库文章、按分节草拟/更新/翻译文章、管理工单的评论/分派/附件。采用 OAuth 2.1 PKCE 按用户认证，不支持静态 API token；以 stdio 本地运行或 HTTP 远程部署，Node.js>=22 环境下通过 npm 分发。覆盖 Support 与 Guide API，不覆盖 Talk/Explore/Sell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OAuth 2.1 PKCE 按用户授权，明确不支持 API token 模式
- 工具面三种注册模式（all/namespace/single）并可过滤为只读
- 大文章按 h1/h2/h3 分节读写，降低 token 消耗
- 工单图片以原生 MCP image 内容返回给客户端模型

## 适用场景

- 在对话中用自然语言查询与分派 Zendesk 工单
- 让助手维护多语言 Help Center 文章
- 让最终客户在自己的助手中提交与跟踪支持请求

## 场景标签

`语义搜索` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L10: A Model Context Protocol (MCP) server that
> L94: - Two deployment shapes, same auth story, on a lean stack. Run it on your laptop
> L97:  TypeScript SDK plus `zod`, speaking to the Zendesk Support and Help Center

## 星数曲线

```mermaid
xychart-beta
    title "fruggr/zendesk-mcp-server 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d5166caf167b` · [字段定义](../../DATASET.md)*
