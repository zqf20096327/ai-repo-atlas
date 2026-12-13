# Esri/esri-developer-agent-skills

⭐ 53 · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Esri/esri-developer-agent-skills) · [官网](https://github.com/Esri/esri-agent-skills) · 组织维护

**面向 agent 的 ArcGIS 开发技能与官方文档 MCP 服务器**

Esri 官方发布的 agent 技能集合，包含可安装插件、可复用 skills 与 Esri 托管的 MCP 服务器（供 agent 检索 ArcGIS 官方开发者文档）。技能覆盖 ArcGIS 应用需求梳理、认证模式，以及 13 种 SDK/API 的开发指引（JavaScript/.NET/Flutter/Unity/Unreal 等）。安装方式：兼容客户端经 marketplace 安装插件，或用 npx 命令安装单个技能；MCP 服务器需在客户端单独配置 Streamable HTTP 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件捆绑 skills 与 MCP 服务器，兼容 Agent Plugins 1.0 规范
- Esri 托管的文档检索 MCP 服务器
- 13 个 SDK/API 技能（含 2 个核心技能）
- 支持 npx 按需安装单个技能或手动复制

## 适用场景

- 让 AI agent 按官方文档生成 ArcGIS SDK 代码
- agent 开发中自动遵循 ArcGIS 认证模式与应用要求
- 通过 MCP 让 agent 检索 ArcGIS 开发者文档

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Esri Developer Agent Skills provides an installable plugin, reusable skills, and an Esri-hosted MCP server for offic
> L15: - **Esri MCP server for developer documentation** (`esri-mcp-server-for-developer-documentation`): Esri-hosted MCP 

## 星数曲线

```mermaid
xychart-beta
    title "Esri/esri-developer-agent-skills 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 13 --> 56
    line [16, 18, 23, 26, 30, 31, 33, 34, 35, 36, 37, 39, 42, 45, 46, 47, 48, 49, 51, 52, 53]
```

2026-11-14 16 → 2026-12-13 53（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `693cb8025479` · [字段定义](../../DATASET.md)*
