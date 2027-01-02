# web-mcp/web-mcp

⭐ 53 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/web-mcp/web-mcp) · [官网](https://chromewebstore.google.com/detail/web-mcp-browser-mcp-servi/acdlpjcmkabbmhpibedepbfdankiagoc) · 组织维护 · 中文 README

**浏览器中的远程 MCP 服务器测试与调试工具**

将 MCP Inspector 带到网页与浏览器工具栏的工具：连接 Model Context Protocol 服务器，运行其工具并检查交互消息。无需安装本地服务器或扩展即可开始；Inspector 中可添加 Streamable HTTP 或 SSE 端点，走 OAuth 或 API key 鉴权，检查工具输入、资源与 prompts，并在 Protocol/Network 视图中比对 JSON-RPC 消息与 HTTP 状态定位失败调用。提供 Chrome/Edge 浏览器扩展；遗留的「浏览器作为 MCP 服务器」功能不再维护。构建需 Node.js 24、pnpm 与 Bun。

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

- 网页版 Inspector：连接远程 MCP 服务器、运行工具、查看 JSON-RPC 消息
- 支持 Streamable HTTP 与 SSE 端点，OAuth 流程与请求头 API key 鉴权
- 提供 Chrome/Edge 浏览器扩展，可经用户批准中继被 CORS 阻止的请求
- 内置远程 MCP 服务器目录，按类别浏览，标注 No auth / No extension 徽章

## 适用场景

- 在浏览器里快速调用公开 MCP 服务器的工具进行验证
- 调试自建的 MCP 服务器：检查鉴权、追踪失败调用
- 按类别浏览并发现可用的远程 MCP 服务器

## 场景标签

 · 领域:AI 生态/开发者工具

## 证据(README 行号)

> L9: Web MCP brings MCP Inspector to the web and the browser toolbar. Connect to a Model Context Protocol (MCP) server, r
> L30: In Inspector, choose **Add Servers**, paste the endpoint URL, select **Streamable HTTP** or **SSE**, and turn the s
> L33: - **Explore capabilities.** Inspect tool inputs, read resources, try prompts, and preview interactive MCP Apps.

## 星数曲线

```mermaid
xychart-beta
    title "web-mcp/web-mcp 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 52 --> 55
    line [54, 53, 53]
```

2026-12-28 54 → 2027-01-02 53（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bbcbf2c48a07` · [字段定义](../../DATASET.md)*
