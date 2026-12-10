# video-db/agent-toolkit

⭐ 50 · Python · 推送 2026-12-04 · [GitHub](https://github.com/video-db/agent-toolkit) · [官网](https://docs.videodb.io) · 组织维护

**将 VideoDB 接入 Claude/ChatGPT 等 agent 的旧版工具包**

video-db 面向 agent 的早期版本仓库，工作已转移至 VideoDB skills（Claude/ChatGPT 插件、托管 MCP 服务器、编码 agent 的 SDK 技能）。本仓库保留原本地 MCP 服务器 `uvx videodb-director-mcp`（仍发布于 PyPI）、`llms.txt` 文件与模型上下文协议相关代码和安装说明。接入路径包括一键添加到 Claude/ChatGPT、远程 MCP 端点 `https://mcp.videodb.io/mcp`、`npx skills add video-db/skills`；托管方式无需本地安装进程，免费 VideoDB 账户含 $10 额度。README 明确声明本仓库为更早版本，新工作不再进入本仓库。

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

- 提供远程托管 MCP 服务器端点 mcp.videodb.io/mcp，接入后无需本地进程
- 本地 MCP 服务器 videodb-director-mcp 仍在 PyPI，代码保留在本仓库
- 提供 llms.txt / llms-full.txt 供 agent 读取的文档入口
- 支持 Claude、ChatGPT、Cursor 及编码 agent 多种接入方式

## 适用场景

- 把 VideoDB 视频能力接入 Claude 或 ChatGPT 会话
- 为 Cursor 等 MCP 客户端配置 VideoDB 远程服务器
- 通过技能包让编码 agent 使用 VideoDB 做视频处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: This repo is the earlier version of VideoDB for agents. It came before VideoDB skills, and skills is where the work 
> L8: ## Connect VideoDB to your agent
> L14: |**Cursor and other MCP clients**|Add `https://mcp.videodb.io/mcp` as a remote MCP server. Setup guide|

## 星数曲线

```mermaid
xychart-beta
    title "video-db/agent-toolkit 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-12-10"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-11 49 → 2026-12-10 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6a4f46ad54ed` · [字段定义](../../DATASET.md)*
