# ggui-ai/ggui

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/ggui-ai/ggui) · [官网](https://ggui.ai) · 组织维护

**为 AI agent 按需生成交互式 UI 的开放协议与参考运行时**

GGUI 定义了一个生成式 UI 的开放协议：agent 通过 MCP 工具（ggui_render/ggui_update/ggui_consume）以自然语言描述推送界面，经 WebSocket 在用户浏览器实时渲染，用户点击事件回流给 agent。本仓库提供协议定义与参考运行时，可用 `ggui serve` 自托管，或接入托管云 mcp.ggui.ai；配合任何支持 MCP 的 agent 运行时（Claude Desktop、claude.ai 等），无需账号与云基础设施。当前处于 pre-1.0 公开预览，协议仍在变动，需锁定精确版本；本地 UI 生成需提供模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 工具面：ggui_render/ggui_update/ggui_handshake/ggui_consume 完成渲染、更新与手势回传
- 支持 Claude Agent SDK、OpenAI Agents SDK、Google ADK 的端到端示例
- blueprint 机制：模板匹配优先、回退到 LLM 全量生成
- 自托管 `ggui serve` 或使用托管端点 mcp.ggui.ai，零账号、零托管基础设施

## 适用场景

- 给 MCP agent 加上可交互的图形界面而不写前端代码
- 在 claude.ai 中以自定义 connector 测试自托管 MCP 服务
- 用 blueprint/gadget 沉淀可复用的界面模板与客户端组件库

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  GGUI is an open protocol for generative UI — a runtime-negotiated data contract between AI agents and human users.
> L12: This repo is the **open protocol + reference runtime**. Self-host with `ggui serve`; pair against any MCP-aware age

## 星数曲线

```mermaid
xychart-beta
    title "ggui-ai/ggui 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-10", "2026-12-01"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-10-29 43 → 2026-12-01 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ac629ee3f3ff` · [字段定义](../../DATASET.md)*
