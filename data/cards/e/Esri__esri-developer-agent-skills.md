# Esri/esri-developer-agent-skills

⭐ 65 · Shell · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Esri/esri-developer-agent-skills) · [官网](https://github.com/Esri/esri-agent-skills) · 组织维护

**ArcGIS 开发者 agent 技能包与文档 MCP 服务器**

Esri 提供的可安装插件、可复用技能与官方文档 MCP 服务器：技能引导 agent 完成 ArcGIS 应用需求收集、认证流程，以及使用 ArcGIS 各 SDK/API 与开源库（CesiumJS、OpenLayers、Leaflet 等）开发。插件遵循 Agent Plugins 1.0 规范，将技能与 Esri 托管的 MCP 服务器打包为单一安装单元；兼容客户端可经 marketplace 安装，也可用 npx 单独安装技能并手动配置 MCP 端点。支持 GitHub Copilot CLI、VS Code、Claude Code、Cursor 等多种客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遵循 Agent Plugins 1.0 规范的插件打包（技能+MCP 服务器）
- Esri 托管的 MCP 服务器支持搜索官方 ArcGIS 开发者文档
- 覆盖 15+ SDK/API 技能：JavaScript、Python、.NET、Flutter、Unity、Unreal 等
- 支持 marketplace 安装、npx 单技能安装与手动复制三种方式

## 适用场景

- 让编码 agent 按 ArcGIS 认证模式与 SDK 规范生成代码
- 为 agent 接入官方 ArcGIS 开发者文档检索
- 为多客户端（VS Code/Claude Code/Cursor 等）配置 ArcGIS 开发技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Esri Developer Agent Skills provides an installable plugin, reusable skills, and an Esri-hosted MCP server for offic
> L15: - **Esri MCP server for developer documentation** (`esri-mcp-server-for-developer-documentation`): Esri-hosted MCP 

## 星数曲线

```mermaid
xychart-beta
    title "Esri/esri-developer-agent-skills 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30 --> 68
    line [33, 34, 35, 36, 37, 39, 42, 45, 46, 47, 48, 49, 51, 52, 53, 54, 55, 56, 59, 60, 62, 63, 65]
```

2026-11-25 33 → 2026-12-24 65（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8e3e3805dcbb` · [字段定义](../../DATASET.md)*
