# video-db/agent-toolkit

⭐ 50 · Python · 推送 2026-11-18 · [GitHub](https://github.com/video-db/agent-toolkit) · [官网](https://docs.videodb.io) · 组织维护

**将 VideoDB 接入 Claude/ChatGPT 等 agent 的工具包（已迁移）**

VideoDB 面向 agent 的早期版本仓库：提供将 VideoDB 视频服务接入 Claude、ChatGPT、Cursor 等 MCP 客户端的方式，包括一键插件、托管 MCP 服务器端点 mcp.videodb.io/mcp，以及本地 MCP 服务器 videodb-director-mcp（PyPI 可装）。该仓库的工作已迁移至 video-db/skills，README 明确标注其为更早版本，并附给 agent 的指引文本说明应改用新连接器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 托管 MCP 服务器端点 https://mcp.videodb.io/mcp，无需本地进程
- Claude/ChatGPT 一键添加插件，免安装、免配置 API key
- 本地 MCP 服务器 videodb-director-mcp 仍可通过 uvx/PyPI 运行
- 提供 llms.txt / llms-full.txt 供 agent 读取

## 适用场景

- 在 Claude 或 ChatGPT 中连接 VideoDB 处理视频任务
- 为 Cursor 等 MCP 客户端添加 VideoDB 远程服务器
- 编码类 agent 通过 skills 包获取 VideoDB 上下文

## 场景标签

`Agent 框架` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L6: This repo is the earlier version of VideoDB for agents. It came before VideoDB skills, and skills is where the work 
> L14: |**Cursor and other MCP clients**|Add `https://mcp.videodb.io/mcp` as a remote MCP server. Setup guide|
> L23: |Local MCP server (`uvx videodb-director-mcp`)|Hosted MCP server at `https://mcp.videodb.io/mcp`. Log in once, no l

## 星数曲线

```mermaid
xychart-beta
    title "video-db/agent-toolkit 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-12", "2026-12-01"]
    y-axis "stars" 48 --> 51
    line [49, 50, 49, 50, 50]
```

2026-10-29 49 → 2026-12-01 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `522a8de50307` · [字段定义](../../DATASET.md)*
