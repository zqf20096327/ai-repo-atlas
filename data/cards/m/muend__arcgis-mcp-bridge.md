# muend/arcgis-mcp-bridge

⭐ 30 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/muend/arcgis-mcp-bridge) · [官网](https://pypi.org/project/arcgis-mcp-bridge/) · 个人维护

**让 Claude 等 MCP 主机通过 MCP 调用 ArcGIS Pro ArcPy 的本地桥接服务器**

一个本地优先的 MCP 服务器，通过 stdio 上的 JSON-RPC 2.0 向 Claude Desktop、Cursor 等 MCP 主机暴露 ArcGIS Pro 的 ArcPy 地理处理引擎。采用双层双进程架构：Layer A 为异步事件驱动服务器（FastMCP），Layer B 为 ArcPy 隔离子进程 worker，原生崩溃不影响服务器。提供 100 个声明式工具（10 个垂直领域），含 PathGuard 沙箱路径校验、破坏性工具的 confirm 门禁、128 个单元测试。运行前提为 Windows、已许可的 ArcGIS Pro 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 个声明式地理处理工具，覆盖图层管理、栅格、网络分析、空间统计等 10 类
- 双层双进程架构实现 ArcPy 原生崩溃隔离
- PathGuard 沙箱在两个进程中对路径角色做读写校验
- 10 个破坏性工具要求显式 confirm 令牌才执行

## 适用场景

- 通过对话让 Claude 执行缓冲区、融合等 GIS 地理处理操作
- 将手绘草图照片配准并写入地理数据库要素类
- 以安全沙箱方式对 ArcGIS 数据做批量字段与拓扑编辑

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: A secure, local-first, asynchronous MCP server exposing ArcGIS Pro's ArcPy
> L16: engine to Claude Desktop and other MCP hosts over stdio JSON-RPC.
> L102:     A[Claude Desktop / Cursor] -->|JSON-RPC over stdio| B[Layer A · MCP Protocol Host]

## 星数曲线

```mermaid
xychart-beta
    title "muend/arcgis-mcp-bridge 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 29, 30, 30]
```

2026-11-22 26 → 2026-12-21 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `13ba6630eb44` · [字段定义](../../DATASET.md)*
