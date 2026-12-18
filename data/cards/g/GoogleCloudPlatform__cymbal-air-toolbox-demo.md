# GoogleCloudPlatform/cymbal-air-toolbox-demo

⭐ 350 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/GoogleCloudPlatform/cymbal-air-toolbox-demo) · [官网](https://github.com/googleapis/genai-toolbox/) · 组织维护

**面向开发者的航空客服 Agent 参考实现，经 MCP Toolbox 查询云数据库**

GoogleCloudPlatform 提供的演示项目（声明非官方支持产品），构建了虚构航空公司 Cymbal Air 的客服助手，回答航班查询与 SFO 机场设施问题。架构分三层：面向用户的 Agent 应用、作为中间件的 MCP Toolbox 服务器（将数据库操作暴露为工具，负责鉴权、连接池、缓存）、可替换的数据库。Agent 采用 LLM 决策工具调用顺序的编排模型，并用 RAG 检索数据库信息以降低幻觉。提供克隆仓库、下载 Toolbox 二进制、配置数据库、本地或 Cloud Run 部署的步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 基于编排模型自主决定调用哪些工具及顺序（如 find_flights、list_amenities）
- MCP Toolbox 中间件将数据库操作暴露为工具，处理认证授权与连接池
- RAG 检索数据增强提示，回答基于数据库内容
- 数据库设计为可替换，tools.yaml 可自定义工具

## 适用场景

- 学习如何用 LangGraph、RAG 与 MCP Toolbox 构建 Agent 应用
- 让 Agent 查询 Google Cloud 数据库中的业务数据
- 以本 demo 为起点定制自己的数据库工具集

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L14: This project provides a production-quality reference implementation for building
> L18: This demonstration features Cymbal Air, a fictional airline. The application
> L64: 1. **Application** -- The user-facing agentic app that orchestrates the

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/cymbal-air-toolbox-demo 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-18"]
    y-axis "stars" 349 --> 353
    line [352, 351, 350, 351, 350]
```

2026-11-19 352 → 2026-12-18 350（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1d93d28dfc59` · [字段定义](../../DATASET.md)*
