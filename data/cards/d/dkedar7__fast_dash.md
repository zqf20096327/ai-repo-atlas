# dkedar7/fast_dash

⭐ 130 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dkedar7/fast_dash) · [官网](https://docs.fastdash.app) · 个人维护

**一个装饰器把 Python 函数变为 Web 应用，支持聊天与 MCP**

Fast Dash 通过检查 Python 函数签名，按类型提示和默认值选择 UI 组件，并将函数体作为回调构建 Plotly Dash 应用。支持传 chat=True 生成流式聊天界面（不内置 LLM 提供商），可接入 chat 模型自动构建 LangChain 助手并调用 agent_toolkit 提供的工具；传 mcp_server=True 后同一端口同时提供 Web UI 与 MCP 服务器，供 MCP 客户端检查和驱动应用。提供组件覆盖表、Mosaic 布局、级联输入、多函数标签页与多步骤流水线等模式。以 pip 包分发，MIT 许可。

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

- 函数签名与类型提示自动映射为 UI 组件（约 20 种输入/输出组件）
- chat=True 生成流式聊天界面，不内置 LLM 提供商
- mcp_server=True 使应用可被 Claude Code、Cursor 等 MCP 客户端驱动
- 支持多函数标签页与多步骤流水线（steps=）

## 适用场景

- 把数据分析函数快速包装成可分享的 Web 应用
- 为已有函数或仪表盘添加 AI 助手并让助手操作应用
- 让 MCP 客户端以编程方式检查和驱动数据应用

## 场景标签

 · 领域:开发者工具/Web 应用框架

## 证据(README 行号)

> L31: Fast Dash inspects your Python function's signature, picks UI components from the type hints and default values, an
> L269: Pass `mcp_server=True` and your app serves a web UI **and** an MCP server — built on Dash's native MCP (Dash ≥ 4.3

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/fast_dash 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 129 --> 131
    line [130, 130]
```

2026-12-02 130 → 2027-01-01 130（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1a45c2a5930a` · [字段定义](../../DATASET.md)*
