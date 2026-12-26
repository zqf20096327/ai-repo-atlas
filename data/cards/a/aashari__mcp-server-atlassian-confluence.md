# aashari/mcp-server-atlassian-confluence

⭐ 63 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/aashari/mcp-server-atlassian-confluence) · 个人维护

**把 AI 助手接入 Atlassian Confluence 知识库的 MCP 服务器**

Node.js/TypeScript 实现的 MCP 服务器，提供 5 个通用工具（conf_get/post/put/patch/delete）访问任意 Confluence API 端点，支持空间与页面读取（内容转 Markdown）、CQL 搜索及内容创建更新。默认输出 TOON 格式以减少 token 消耗，支持 JMESPath 过滤与超长响应截断处理。配置方式包括环境变量、.env 与 ~/.mcp/configs.json，附带镜像 MCP 工具的 CLI。需要 Confluence API Token 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个通用工具覆盖任意 Confluence API 端点的读写删除
- TOON 输出格式与 JMESPath 过滤降低 token 消耗
- 提供与 MCP 工具同参数的 CLI 终端访问
- 支持 STDIO 与 HTTP 两种传输模式

## 适用场景

- 用自然语言在 Confluence 中检索文档与知识库文章
- 通过 AI 助手创建、更新页面并添加评论
- 让 Cursor、Continue.dev 等 MCP 客户端读取团队文档

## 场景标签

 · 领域:LLM 基础设施/MCP 连接器

## 证据(README 行号)

> L62: Most AI assistants support MCP (Cursor AI, Continue.dev, and others). Install the server globally:
> L101: This MCP server provides 5 generic tools that can access any Confluence API endpoint:

## 星数曲线

```mermaid
xychart-beta
    title "aashari/mcp-server-atlassian-confluence 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-11-27 63 → 2026-12-26 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4e07e24238e4` · [字段定义](../../DATASET.md)*
