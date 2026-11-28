# ksylvan/fabric-mcp

⭐ 88 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/ksylvan/fabric-mcp) · 个人维护

**把 Fabric AI 框架接入 MCP 客户端的协议桥接服务器**

实现一个独立的 MCP 服务器，将 Model Context Protocol 请求翻译为对运行中 Fabric 实例（fabric --serve）REST API 的调用，使 IDE 扩展、聊天界面等 MCP 客户端能直接使用 Fabric 的模式（patterns）、模型列表、策略与配置。同时把 Fabric 模式暴露为 MCP prompts 供可感知 prompt 的客户端发现与调用，支持 stdio 与 HTTP 流式两种传输方式。功能已声明完成，需 Python ≥3.10 与运行中的 Fabric 服务。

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

- 提供列出模式、获取模式详情、运行模式、列出模型/策略、读取配置等 MCP 工具
- 将 Fabric patterns 暴露为 MCP prompts，可在客户端直接调用模板
- 支持 stdio（默认）与 HTTP streamable 两种传输方式
- 通过环境变量配置 Fabric REST API 地址、API key 与日志级别

## 适用场景

- 在 IDE 的 AI 助手中调用 Fabric 的代码解释/重构模式
- 在 MCP 兼容聊天界面中使用自定义 Fabric prompt 模板
- 为多个 MCP 客户端统一暴露一套 Fabric 配置与模式

## 场景标签

 · 领域:LLM 基础设施/协议集成

## 证据(README 行号)

> L17: This project implements a standalone server that bridges the gap between [Daniel Miessler's Fabric framework][fabri
> L27: - **Fabric MCP Server:** This project acts as an MCP server, translating MCP requests into calls to a running Fabri
> L35: - **Expose Fabric Functionality:** Provide MCP tools to list patterns, get pattern details, run patterns, list mode

## 星数曲线

```mermaid
xychart-beta
    title "ksylvan/fabric-mcp 星数(近 3 点)"
    x-axis ["2026-10-26", "2026-11-22", "2026-11-28"]
    y-axis "stars" 87 --> 90
    line [89, 88, 88]
```

2026-10-26 89 → 2026-11-28 88（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `fdc0a14b31d8` · [字段定义](../../DATASET.md)*
