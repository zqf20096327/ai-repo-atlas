# muend/arcgis-mcp-bridge

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/muend/arcgis-mcp-bridge) · [官网](https://pypi.org/project/arcgis-mcp-bridge/) · 个人维护

**向 Claude Desktop 等暴露 ArcPy 引擎的本地 MCP 服务器**

一个运行在 Windows、依赖已授权 ArcGIS Pro 安装的 MCP 服务器，通过 stdio JSON-RPC 将 ArcPy 引擎暴露给 Claude Desktop 等 MCP 宿主。采用双层进程隔离架构：事件驱动的协议层与按任务派生的 ArcPy 工作进程分离，原生崩溃不波及服务器。提供 100 个声明式地理处理工具（10 个垂直类别）、路径参数 PathGuard 沙箱、十个状态变更工具的 confirm 确认门控。以 pip/uv 安装引导包后克隆 ArcGIS Pro 的 Python 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 个声明式地理处理工具，覆盖 10 个垂直类别
- 双层进程隔离：协议层与 ArcPy 工作进程分离，原生崩溃不终止服务器
- PathGuard 路径沙箱与十个破坏性工具的 confirm: true 门控
- 手绘草图到 GIS 要素类的视觉管线（ORB+RANSAC 配准）

## 适用场景

- 用自然语言驱动 Claude 执行缓冲区、融合等地理处理操作
- 批量管理 GDB 中的要素类、字段与地图图层
- 手绘地块边界照片直接转为地理数据库要素类
- 导出 PDF/PNG 制图布局与空间统计热力分析

## 场景标签

 · 领域:地理信息/LLM 工具桥接

## 证据(README 行号)

> L15: A secure, local-first, asynchronous MCP server exposing ArcGIS Pro's ArcPy
> L106:     A[Claude Desktop / Cursor] -->|JSON-RPC over stdio| B[Layer A · MCP Protocol Host]

## 星数曲线

```mermaid
xychart-beta
    title "muend/arcgis-mcp-bridge 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 27 --> 33
    line [28, 29, 30, 31, 32, 32]
```

2026-12-03 28 → 2027-01-01 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `82ea104198be` · [字段定义](../../DATASET.md)*
