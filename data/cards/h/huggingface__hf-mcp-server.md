# huggingface/hf-mcp-server

⭐ 326 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/huggingface/hf-mcp-server) · [官网](https://huggingface.co/mcp) · 组织维护

**官方 MCP 服务器：让 LLM 客户端接入 Hugging Face Hub 与 Gradio 应用**

Hugging Face 官方 MCP Server，将 LLM 客户端连接到 Hugging Face Hub 与数千个 Gradio AI 应用。支持 STDIO 与 StreamableHTTP（无状态 JSON 模式）两种传输，默认端口 3000，提供 `/metrics` 管理页面展示服务器状态、方法指标与 Skills/Events 活动看板。通过 `bouquet` 参数切换工具集：openai 套件提供 Hub 文件系统、仓库搜索与创建、Space、Jobs、沙箱工具；ptc 套件提供 53 个类型化函数。可通过 npx、Docker 运行，或直接在 Claude Desktop、Claude Code、Gemini CLI、VSCode、Cursor 中添加。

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

- 官方 MCP 端点 https://huggingface.co/mcp，支持 STDIO 与 StreamableHTTP 传输
- bouquet 工具集切换：Hub 文件系统/仓库搜索/Space/Jobs/沙箱，PTC 套件含 53 个类型化函数
- 内置管理 Web 界面：服务器状态、方法指标、Skills 与 Events 活动看板
- 提供 npx 包与 Docker 镜像两种本地运行方式

## 适用场景

- 在 Claude Desktop/Claude Code 中接入 Hugging Face Hub 搜索与读写仓库
- 通过 MCP 让客户端调用 Gradio Spaces 与 HF Jobs、沙箱工具
- 本地或自托管部署 MCP Server 并通过 /metrics 页面监控

## 场景标签

 · 领域:LLM 基础设施/MCP 工具服务

## 证据(README 行号)

> L3: Welcome to the official Hugging Face MCP Server 🤗. Connect your LLM to the Hugging Face Hub and thousands of Gradio 
> L80:  - (`/mcp`) MCP Implementations of Hub API and Search endpoints for integration with MCP Servers.
> L117: You can run the MCP Server locally with either `npx` or `docker`.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-mcp-server 星数(近 15 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 307 --> 327
    line [310, 312, 308, 314, 316, 317, 319, 321, 322, 323, 325, 324, 325, 326, 326]
```

2026-10-30 310 → 2026-12-02 326（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `195760f6c42b` · [字段定义](../../DATASET.md)*
