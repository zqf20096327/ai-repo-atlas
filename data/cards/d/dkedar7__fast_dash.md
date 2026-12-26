# dkedar7/fast_dash

⭐ 130 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dkedar7/fast_dash) · [官网](https://docs.fastdash.app) · 个人维护

**把 Python 函数一键变成交互式 Web 应用的框架**

Fast Dash 是一个 Python 库：通过 @fastdash 装饰器检查函数签名，按类型提示与默认值自动选择 UI 组件（文本框、滑块、CSV 上传、Plotly 图表等），将函数体作为回调部署为 Plotly Dash 应用。另支持 chat=True 构建流式聊天界面（不内置 LLM 提供商，由用户自选），传入 chat 模型可自动构建基于 LangChain 的应用内助手；mcp_server=True 使同一端口同时提供 MCP 服务器，供 Claude Code、Cursor 等代理读取和驱动应用。MIT 许可，pip 安装。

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

- 按函数类型提示自动生成 UI 组件并部署为 Dash 应用
- chat=True 生成流式聊天界面，不绑定 LLM 提供商
- mcp_server=True 在同一端口暴露 MCP 服务器，供代理检查与驱动应用
- 支持多函数标签页、steps 多步向导与 mosaic 布局

## 适用场景

- 把数据处理或 ML 函数快速发布为可分享的网页应用
- 为自己的函数应用接入一个可操作界面的聊天助手
- 让 Claude Code / Cursor 等代理通过 MCP 检查和操控已部署的应用
- 构建带多步向导的数据分析流水线界面

## 场景标签

 · 领域:开发框架/Web 应用构建

## 证据(README 行号)

> L31: Fast Dash inspects your Python function's signature, picks UI components from the type hints and default values, an
> L265: ## Drive your app from an AI agent (MCP)
> L267: Pass `mcp_server=True` and your app serves a web UI **and** an MCP server — built on Dash's native MCP (Dash ≥ 4.3

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/fast_dash 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 129 --> 131
    line [130, 130]
```

2026-11-27 130 → 2026-12-26 130（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c73788b3f4f0` · [字段定义](../../DATASET.md)*
