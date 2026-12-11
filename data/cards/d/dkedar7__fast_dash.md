# dkedar7/fast_dash

⭐ 130 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/dkedar7/fast_dash) · [官网](https://docs.fastdash.app) · 个人维护

**给开发者：一行装饰器把 Python 函数变成可分享的 Web 应用**

Fast Dash 是一个 Python 库，检查函数签名的类型提示与默认值，自动生成对应 UI 组件，并以 Plotly Dash 应用形式启动服务，通常不超过五行代码。支持 chat=True 构建流式聊天界面（LLM 提供方由用户自选）、通过 agent_toolkit 构建 LangChain 助手、以 mcp_server=True 暴露 MCP 服务器供 Claude Code/Cursor 等客户端驱动应用。提供 pypi 安装；MCP 路由无鉴权，多函数与 steps 模式不支持 MCP。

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

- @fastdash 装饰器按类型提示自动选择输入/输出组件
- chat=True 将回调变成流式聊天应用，LLM 提供方自选
- mcp_server=True 在同一端口暴露 MCP 服务器，支持 agent 经 set_input/invoke 驱动应用
- 内置组件库：Text/Slider/Upload/Graph/Table/Chat/Download 等

## 适用场景

- 把数据处理或机器学习函数快速发布为可交互网页
- 为自己的模型或函数构建流式聊天界面
- 让 MCP 客户端 agent 读取并操作应用输入

## 场景标签

 · 领域:开发工具/Web 应用框架

## 证据(README 行号)

> L3:  Turn any Python function into a web app with a single decorator ⚡
> L263: ## Drive your app from an AI agent (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/fast_dash 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-12-11"]
    y-axis "stars" 128 --> 131
    line [129, 130, 130]
```

2026-11-12 129 → 2026-12-11 130（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3b24b806c0ac` · [字段定义](../../DATASET.md)*
