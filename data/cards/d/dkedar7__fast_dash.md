# dkedar7/fast_dash

⭐ 130 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dkedar7/fast_dash) · [官网](https://docs.fastdash.app) · 个人维护

**把 Python 函数一键变成交互式 Web 应用的框架**

Fast Dash 通过装饰器读取 Python 函数签名，按类型提示与默认值自动选择 UI 组件，生成并运行 Plotly Dash 应用，无需编写前端与回调。支持 chat=True 构建流式聊天应用（不带内置 LLM 提供商）、多函数标签页、多步骤向导、级联输入与 ASCII 布局。可开启 MCP 服务器让 Claude Code、Cursor 等 agent 检查并驱动应用界面。默认后端为 Flask，可选切换 FastAPI ASGI 后端以获得 WebSocket 推送。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @fastdash 装饰器从函数签名与类型提示自动生成 UI 组件并启动 Dash 服务
- chat=True 支持流式聊天应用，可接受 LangGraph 图或聊天模型实例
- mcp_server=True 使应用同时提供 web UI 与 MCP 服务器（同端口）
- 提供类型提示→组件映射表与 Text/Upload/Graph 等内置组件

## 适用场景

- 把已有的 Python 函数快速部署为可分享的 Web 应用
- 为自己的应用挂接一个可读取并操作界面的 AI agent
- 构建带多步骤流程的数据分析或演示工具

## 场景标签

 · 领域:开发者工具/应用框架

## 证据(README 行号)

> L31: Fast Dash inspects your Python function's signature, picks UI components from the type hints and default values, an
> L265: ## Drive your app from an AI agent (MCP)
> L57: Pass `chat=True` and your callback becomes a streaming chat app — a composer, a

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/fast_dash 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 129 --> 131
    line [130, 130]
```

2026-11-28 130 → 2026-12-27 130（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e1231370391b` · [字段定义](../../DATASET.md)*
