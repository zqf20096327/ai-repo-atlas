# video-db/agent-toolkit

⭐ 50 · Python · 推送 2026-12-29 · [GitHub](https://github.com/video-db/agent-toolkit) · [官网](https://docs.videodb.io) · 组织维护

**VideoDB 早期 agent 接入工具包，现迁移至 VideoDB skills**

video-db 的 agent toolkit 仓库是其早期版本，主体工作已迁移到 VideoDB skills（Claude/ChatGPT 插件、托管 MCP 服务器与编码 agent 的 SDK 技能）。README 提供接入路径表：Claude 与 ChatGPT 一键添加，MCP 客户端配置远程 MCP 端点 mcp.videodb.io，带 shell 的编码 agent 用 npx 安装 skills。原本地 MCP 服务器 videodb-director-mcp 仍在 PyPI，安装说明保留在本仓库 modelcontextprotocol 目录，但新开发集中于托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 Claude、ChatGPT 一键接入 VideoDB 的入口，无需安装与 API key 配置
- 提供远程 MCP 服务器端点 https://mcp.videodb.io/mcp 供 Cursor 等 MCP 客户端使用
- 原本地 MCP 服务器 videodb-director-mcp 仍在 PyPI，代码保留在本仓库
- 包含面向 agent 的 llms.txt 与 SDK 上下文（已迁移至 videodb.io 与 video-db/skills）

## 适用场景

- 让 Claude 或 ChatGPT 直接操作 VideoDB 做视频处理
- 在 Cursor 等 MCP 客户端中接入 VideoDB 托管 MCP 服务
- 为编码 agent 安装 VideoDB 技能处理视频任务

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: This repo is the earlier version of VideoDB for agents. It came before VideoDB skills, and skills is where the work 
> L14: |**Cursor and other MCP clients**|Add `https://mcp.videodb.io/mcp` as a remote MCP server. Setup guide|
> L23: |Local MCP server (`uvx videodb-director-mcp`)|Hosted MCP server at `https://mcp.videodb.io/mcp`. Log in once, no l

## 星数曲线

```mermaid
xychart-beta
    title "video-db/agent-toolkit 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-03 50 → 2027-01-01 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `66da1cf806e5` · [字段定义](../../DATASET.md)*
