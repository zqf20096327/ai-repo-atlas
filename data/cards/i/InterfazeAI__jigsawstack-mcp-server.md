# InterfazeAI/jigsawstack-mcp-server

⭐ 23 · TypeScript · 推送 2026-10-27 · [GitHub](https://github.com/InterfazeAI/jigsawstack-mcp-server) · [官网](https://jigsawstack.com/) · 组织维护

**让 AI 模型接入 JigsawStack 服务的 MCP 服务器**

基于 Node.js 和 Express.js 的 Model Context Protocol 服务器，将多个 JigsawStack 工具按目录封装，供 LLM 以模块化方式集成与管理。使用前需在官网注册并获取 JIGSAWSTACK_API_KEY。仓库提供四个工具：AI 网页抓取、AI 网页搜索、基于提示词生成图像（返回 base64 字符串）。安装方式为 git clone 仓库后 npm/yarn 安装依赖，各工具目录内有独立使用说明，通过环境变量配置 API key 后以 npm start 启动，访问 localhost:3000。也可经 Smithery AI 安装。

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

- 按目录封装的 MCP 工具架构，可独立增删更新工具
- 提供 AI 网页抓取、AI 网页搜索、图像生成三类工具
- 支持通过 Smithery AI 安装
- git clone + npm install 的标准 Node.js 安装流程

## 适用场景

- 让 LLM 通过 MCP 协议调用 JigsawStack 的网页抓取与搜索工具
- 通过提示词生成图像并获取 base64 结果
- 为需要接入外部工具的 LLM 应用搭建 MCP 服务

## 场景标签

`网页抓取` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L4: JigsawStack MCP (Model Context Protocol) Server is a versatile platform designed to facilitate the integration and m
> L31: ## What is MCP?

## 星数曲线

```mermaid
xychart-beta
    title "InterfazeAI/jigsawstack-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-18 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `21aea1d51d77` · [字段定义](../../DATASET.md)*
