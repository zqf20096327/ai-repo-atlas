# mcpfinder/mcpfinder

⭐ 17 · JavaScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/mcpfinder/mcpfinder) · [官网](https://mcpfinder.dev) · 个人维护

**供 AI 助手搜索、评估并安装其他 MCP 服务器的 MCP 服务器**

MCPfinder 是一层面向 agent 的 MCP 服务器发现层，聚合 Official MCP Registry 与 Glama 两个数据源（Smithery 因停服已移除）。安装后 AI 客户端可调用 search_mcp_servers、get_server_details、get_install_config、browse_categories 四个工具：按关键词检索、查看信任信号与警告标记、生成针对 Claude Desktop/Cursor/Claude Code/Cline/Windsurf 等客户端格式的配置片段。首次运行从预构建 SQLite 快照引导，避免等待实时同步；检索排序含文本相关性、名称匹配加权与官方注册表存在性。本地经 npx stdio 运行，另提供 Streamable HTTP 托管端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个工具面：搜索、详情、安装配置生成、分类浏览
- 聚合 Official MCP Registry 与 Glama，跨注册表去重
- 为 Claude Desktop、Cursor、Claude Code、Cline、Windsurf 生成对应格式的配置片段
- 首次运行可从预构建 SQLite 快照引导，支持不可变快照文件切换

## 适用场景

- AI 助手缺少某能力时代为查找并安装对应 MCP 服务器
- 为不同 MCP 客户端生成可直接粘贴的连接配置
- 安装前查看服务器的警告标记与所需凭据

## 场景标签

 · 领域:AI 生态/MCP 基础设施

## 证据(README 行号)

> L5: > The MCP server that helps AI agents discover, evaluate, and install other MCP servers.
> L9: MCPfinder is an AI-first discovery layer over the Official MCP Registry and Glama. Install it once, and your assista

## 星数曲线

```mermaid
xychart-beta
    title "mcpfinder/mcpfinder 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bdac0d06a5c2` · [字段定义](../../DATASET.md)*
