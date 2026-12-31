# GoogleCloudPlatform/cymbal-air-toolbox-demo

⭐ 353 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/GoogleCloudPlatform/cymbal-air-toolbox-demo) · [官网](https://github.com/googleapis/genai-toolbox/) · 组织维护

**面向开发者的 Agentic+RAG+MCP Toolbox 数据库客服演示项目**

GoogleCloudPlatform 提供的演示项目（声明非官方支持产品）：构建查询 Google Cloud Databases 的 Agentic 应用参考实现。虚构航空公司 Cymbal Air 的客服助手，通过 LangGraph 的 Agent 编排（LLM 决定调用 find_flights 等工具）、RAG 检索增强、以及 MCP Toolbox 中间件（将数据库操作封装为工具，处理认证鉴权、连接池与缓存）来回答航班与机场设施问题。部署分三步：克隆仓库、下载 Toolbox 二进制、配置数据库与 tools.yaml。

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

- LangGraph Agent 编排：LLM 按用户查询推理选择工具并分解复杂问题
- MCP Toolbox 作为中间件将数据库操作暴露为工具，含认证与连接池
- RAG 检索增强以减少幻觉，检索信息不改变模型本身
- 数据库可替换设计，支持本地或 Cloud Run 部署 Toolbox

## 适用场景

- 搭建连接云数据库的客服类 Agent 应用时参考架构
- 学习 MCP Toolbox 如何把数据库操作封装成 LLM 工具
- 评估 RAG 在数据隐私场景下替代微调的做法

## 场景标签

`Agent 框架` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L14: This project provides a production-quality reference implementation for building
> L66: 1. **MCP Toolbox** -- MCP Toolbox
> L163: ### Running the Agentic Application

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/cymbal-air-toolbox-demo 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 349 --> 354
    line [351, 350, 351, 352, 353, 353]
```

2026-12-02 351 → 2026-12-31 353（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8be37dc64e37` · [字段定义](../../DATASET.md)*
