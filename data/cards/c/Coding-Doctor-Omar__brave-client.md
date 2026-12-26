# Coding-Doctor-Omar/brave-client

⭐ 4 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Coding-Doctor-Omar/brave-client) · [官网](https://pypi.org/project/brave-client/) · 个人维护

**给开发者的 Brave Search 异步 Python 客户端（含 MCP 服务器）**

异步 Python 客户端，通过 search.brave.com 的网页端点获取流式 AI 回答与结构化搜索（网页、图片、新闻、视频、Goggles、自动补全），返回 Pydantic 类型化模型。区别于上游 brave-api-python 之处在于传输层：所有请求以 fetch() 在 ShardX 反检测浏览器页面内发出，按会话轮换代理，4xx 时重建会话重试。内置 FastMCP 服务器（stdio/HTTP），提供搜索与 ask 工具。为非官方项目，端点未公开且可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 AI 回答与多轮对话、多模态图片输入
- 真实浏览器传输（ShardX），按会话轮换代理并在 4xx 时重建会话
- 内置 FastMCP 服务器（stdio 与 HTTP 两种传输）
- 提供 ask/search/流式/多轮/多模态等 9 个可运行示例

## 适用场景

- 在 Python 项目中以类型化接口调用 Brave 搜索与 AI 问答
- 把 Brave 搜索与 ask 工具通过 MCP 接入客户端/Agent
- 需要代理轮换与反检测传输的搜索采集场景

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L16: An async Python client for Brave Search, providing streaming AI answers and structured web search in a single, type
> L79: - Real-browser transport with automatic session and proxy rotation

## 星数曲线

```mermaid
xychart-beta
    title "Coding-Doctor-Omar/brave-client 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `4c328551bb4e` · [字段定义](../../DATASET.md)*
