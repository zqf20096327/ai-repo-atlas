# aaronsb/obsidian-mcp-plugin

⭐ 474 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aaronsb/obsidian-mcp-plugin) · 个人维护

**让 AI 助手经 MCP 直接读写检索 Obsidian 仓库**

以 Obsidian 插件形态内置运行的 MCP 服务器，无需外部 Node 进程或 REST 桥接插件。向 Claude Desktop、Claude Code、VS Code Copilot 等 MCP 客户端通过 HTTP(S) 暴露 8 个工具族，覆盖文件读写搜索、链接图谱遍历、Dataview 与 Bases 查询等操作；权限由用户控制（只读模式、逐操作开关、路径白名单/黑名单）。支持 .mcpb 一键安装、API key 认证、自签证书信任配置，以 MIT 许可发布。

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

- 8 个 MCP 工具族：文件操作、编辑、图谱遍历、Dataview、Bases 等
- 服务器即插件，无外部进程；.mcpb 拖拽安装到 Claude Desktop
- 权限控制：只读模式、逐操作开关、路径 allow/block 列表
- 图谱多跳遍历、反链/正链分析与全文搜索

## 适用场景

- 用 Claude Desktop 对话式检索、总结和创建 Obsidian 笔记
- 让 AI 分析笔记间的链接关系与知识图谱
- 为多客户端提供本地仓库的受控 MCP 接入

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: **Read, write, search, and traverse your Obsidian vault from any AI assistant — through an MCP server that runs _in
> L19: > **New to MCP?** The Model Context Protocol is the open standard that lets AI assistants interact with external to

## 星数曲线

```mermaid
xychart-beta
    title "aaronsb/obsidian-mcp-plugin 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-24", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 470 --> 475
    line [472, 471, 472, 473, 474, 474]
```

2026-12-04 472 → 2027-01-02 474（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `769cc83f84a5` · [字段定义](../../DATASET.md)*
