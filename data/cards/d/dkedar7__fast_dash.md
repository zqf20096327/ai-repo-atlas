# dkedar7/fast_dash

⭐ 130 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dkedar7/fast_dash) · [官网](https://docs.fastdash.app) · 个人维护

**一个装饰器把 Python 函数变成 Web 应用，支持聊天与 MCP**

Fast Dash 是一个 Python 库：读取函数签名的类型提示与默认值，自动选择 UI 组件，生成并运行一个基于 Plotly Dash 的 Web 应用，通常少于五行代码。提供 chat=True 构建流式聊天应用（不绑定 LLM 供应商）、agent_toolkit 自动构建连接应用输入输出的 LangChain 助手，以及 mcp_server=True 在同一端口暴露 MCP 服务器供 Claude Code/Cursor 等 agent 客户端读取与驱动应用。安装方式为 pip，另提供可选的 [agent] 与 [fastapi] 扩展；MCP 路由无认证，多函数与 steps 模式不支持 MCP。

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

- 类型提示自动映射为输入/输出组件（约 20 种类型映射表）
- chat=True 生成流式聊天应用，任意 LLM 供应商由用户自行注入
- mcp_server=True 暴露 MCP 接口，agent 可通过 describe_app/invoke 等工具驱动应用
- 支持多函数标签页应用与 steps= 多步流水线向导

## 适用场景

- 把数据分析和 ML 函数快速包装成可分享的网页演示
- 为已有 Python 函数添加流式聊天助手界面
- 让 MCP agent 检查并操作应用的表单输入与运行

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Turn any Python function into a web app with a single decorator ⚡
> L31: Fast Dash inspects your Python function's signature, picks UI components from the type hints and default values, an
> L269: Pass `mcp_server=True` and your app serves a web UI **and** an MCP server — built on Dash's native MCP (Dash ≥ 4.3

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/fast_dash 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 129 --> 131
    line [130, 130]
```

2026-12-03 130 → 2027-01-02 130（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `19effca425a3` · [字段定义](../../DATASET.md)*
