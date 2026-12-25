# google/mcp

⭐ 4,803 · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/google/mcp) · 组织维护

**给开发者的 Google 官方 MCP 服务器清单与部署指南**

汇总 Google 官方维护的 MCP 服务器资源：包括 BigQuery、Cloud SQL、Spanner 等远程 MCP 服务器端点，以及 Google Workspace、Firebase、Chrome DevTools 等可本地运行或部署到 Google Cloud 的开源 MCP 服务器；附带两个示例 agent 工程（基于 ADK）、部署到 Cloud Run/GKE 的文档、博客与 codelab 链接。Apache 2.0 许可，声明仅供演示用途、非官方支持产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 列出 16 个 Google 托管的远程 MCP 服务器（GA 与公开预览）
- 列出 16 个可本地运行或部署到 Google Cloud 的开源 MCP 服务器
- 提供 ADK 构建的示例 agent（Launch My Bakery、Allstrides）
- 附 Cloud Run/GKE 部署的文档、博客与 codelab 资源

## 适用场景

- 让 agent 通过 MCP 接入 BigQuery、Cloud SQL 等 Google Cloud 服务
- 本地运行 Google Workspace / Firebase 的 MCP 服务器
- 参照示例与 codelab 将自建 MCP 服务器部署到 Cloud Run

## 场景标签

`精选清单` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: This repository contains a list of Google's official Model Context Protocol (MCP) servers, guidance on how to deploy
> L30: You can run these open-source MCP servers locally, or deploy them to Google Cloud (see below).
> L51: * **Launch My Bakery** (`/examples/launchmybakery`)**:** A sample agent built with Agent Development Kit (ADK) that

## 星数曲线

```mermaid
xychart-beta
    title "google/mcp 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4731 --> 4809
    line [4737, 4742, 4746, 4748, 4751, 4752, 4751, 4754, 4758, 4760, 4759, 4760, 4764, 4766, 4768, 4772, 4773, 4774, 4776, 4781, 4787, 4789, 4791, 4794, 4796, 4801, 4803]
```

2026-11-26 4,737 → 2026-12-25 4,803（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bff6a53509aa` · [字段定义](../../DATASET.md)*
