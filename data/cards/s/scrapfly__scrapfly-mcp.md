# scrapfly/scrapfly-mcp

⭐ 16 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/scrapfly/scrapfly-mcp) · [官网](https://scrapfly.io/mcp-cloud) · 组织维护

**为 AI 助手提供实时网页抓取与数据提取的 MCP 服务器**

Scrapfly 官方的 MCP 服务器，通过 Model Context Protocol 让 Claude、Cursor 等 MCP 客户端访问实时网页数据。提供远程托管（mcp.scrapfly.io）与自托管（Go 二进制或 Docker）两种运行方式；自托管版含网页抓取（5 个工具）、Cloud Browser 会话、页面交互（17 个工具）、凭证保管、账户与告警等工具组。抓取功能依赖 Scrapfly API key 或 OAuth2 认证，反爬绕过与代理池由 Scrapfly 平台提供。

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

- 提供远程 HTTP 服务器与自托管（Go 二进制/Docker）两种部署方式
- 自托管版提供 60 个工具：抓取、Cloud Browser 会话、页面交互、凭证保管、告警
- 支持 JS 渲染、代理池（数据中心/住宅/Tor）与反爬绕过（Unblocker）
- 通过 Skills over MCP 扩展发布 Scrapfly 产品技能，支持 skills/list 发现

## 适用场景

- 让 AI 助手读取网页当前价格、房源、新闻等实时内容
- 对复杂页面做 AI 结构化抽取，输出 JSON
- 用 Cloud Browser 会话执行点击、填表等页面交互任务
- 监控页面截图与账户 API 用量

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Give your AI real-time access to any website
> L72: The **Scrapfly MCP Server** connects your AI assistants to live web data through the Model Context Protocol. Transf
> L19: |**Self-hosted**|Go binary (stdio or `-http`) or the Docker image of this repo, see Self-Hosted below|

## 星数曲线

```mermaid
xychart-beta
    title "scrapfly/scrapfly-mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b23a55bfa264` · [字段定义](../../DATASET.md)*
