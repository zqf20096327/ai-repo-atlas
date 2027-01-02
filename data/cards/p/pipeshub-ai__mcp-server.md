# pipeshub-ai/mcp-server

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/pipeshub-ai/mcp-server) · [官网](https://docs.pipeshub.com/mcp/overview) · 组织维护

**让 MCP 客户端接入 PipesHub 企业搜索的远程服务器与 CLI**

PipesHub 提供的 MCP 服务器组件：通过 Streamable HTTP 暴露远程 MCP 端点（/mcp），并提供本地 stdio 桥接与 CLI。工具包括 pipeshub_search、pipeshub_chat、pipeshub_get_record_content、pipeshub_directory 等，按用户权限检索 Jira、Slack、GitHub、Drive 等企业数据源并返回带引用的结果。README 覆盖 OAuth 应用创建、scope 管理及 Cursor、Claude Code、Gemini CLI、Codex CLI、Claude.ai Web、LibreChat 的接入配置；需已有 PipesHub 云端或自托管实例并配置 LLM 后才能检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程 MCP 端点经 Streamable HTTP 提供，客户端直连无需本地 npm 进程
- 权限感知的企业搜索，每人只能检索自己有权访问的内容并附引用
- 提供 OAuth 发现端点与 MCP_SCOPES 环境变量的 scope 上限控制
- 面向 Claude Code 的插件市场安装与 npx skills 技能安装

## 适用场景

- 让编码代理直接问答 Jira、Slack、GitHub、Drive 中的公司内容
- 企业内按员工各自权限安全检索内部知识库
- 为 Cursor/Claude Code/Gemini CLI 等 MCP 客户端统一配置公司搜索工具

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: PipesHub exposes a remote MCP endpoint over **Streamable HTTP** at `/mcp`. MCP Clients connect to this endpoint dire
> L17: > **Looking for the tool reference?** See TOOLS.md for descriptions, arguments, and a decision guide for each tool 

## 星数曲线

```mermaid
xychart-beta
    title "pipeshub-ai/mcp-server 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b0f7d242673c` · [字段定义](../../DATASET.md)*
