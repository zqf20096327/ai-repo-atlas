# gaopengbin/cesium-mcp

⭐ 156 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gaopengbin/cesium-mcp) · [官网](https://gaopengbin.github.io/cesium-mcp/) · 个人维护 · 中文 README

**让 AI 通过 MCP/WebMCP/函数调用控制 CesiumJS 三维地图的运行时**

由 bridge（命令执行核心，60+ 命令）加多个协议适配器组成：浏览器内 Agent、WebMCP 页面级工具、自有 Web 应用 function calling 嵌入、以及供 Claude Desktop/Cursor/Dify 调用的 MCP 运行时（stdio+HTTP）。命令按 12 个工具集组织（视角/实体/图层/热力图/3D Tiles 等），支持中英文工具描述与动态工具集激活；另有面向编码助手的 CesiumJS API 知识库包。运行时通过 npm 提供，浏览器路径无需后端。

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

- 协议无关的 bridge 执行核心提供 60+ 条 Cesium 命令
- 四条集成路径：浏览器 Agent、WebMCP、function calling、MCP 运行时
- 62 个工具按 12 个工具集组织，支持 CESIUM_LOCALE=zh-CN 中文描述
- 通过官方 MCP server-stateless 一致性场景（28/28）

## 适用场景

- 在 Claude Desktop/Cursor/Dify 中通过对话操作三维地球场景
- 给自己的 Web 应用嵌入 AI 地图助手（function calling）
- 让浏览器内 Agent 发现并调用页面级 Cesium 工具
- 用托管 Demo 无安装快速试玩 AI 控图

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  A protocol-agnostic Cesium AI control runtime for MCP, WebMCP, function calling, and browser agents
> L14:  cesium-mcp-bridge is the protocol-agnostic Cesium command executor. Separate adapters expose it to browser-only ag
> L16:  Four integration paths: Browser Agent (simplest, zero backend) · WebMCP (page-local browser tools) · function call

## 星数曲线

```mermaid
xychart-beta
    title "gaopengbin/cesium-mcp 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-27", "2026-12-06", "2026-12-09", "2026-12-20"]
    y-axis "stars" 151 --> 157
    line [152, 153, 154, 155, 156, 156]
```

2026-11-21 152 → 2026-12-20 156（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fc8fe4c85a69` · [字段定义](../../DATASET.md)*
