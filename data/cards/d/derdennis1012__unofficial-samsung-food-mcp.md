# derdennis1012/unofficial-samsung-food-mcp

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/derdennis1012/unofficial-samsung-food-mcp) · [官网](https://samsung-food-mcp.qadsoft.dev/) · 个人维护

**让 AI 客户端操作 Samsung Food 的 MCP 服务器与 CLI**

非官方的 Samsung Food（Whisk）接入工具：因 Samsung Food 无公开 API，该项目复用其 web 应用的私有 gRPC-Web API，以 MCP 服务器（93 个工具）、CLI（sf）、本地 HTTP API 和 Node.js 库四种形式提供膳食计划、购物清单、食谱导入与食品储藏管理。面向 ChatGPT、Claude、Cursor 等 AI 客户端用户及脚本自动化场景。限制：依赖私有 API 随时可能失效，登录会话 14 天有效，可能违反服务条款。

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

- 93 个 MCP 工具（42 只读、35 写、16 破坏性），覆盖膳食计划/购物清单/食谱/储藏
- npx 一条命令登录并自动配置 Claude Code/Claude Desktop/Cursor/VS Code
- 本地 HTTP API 带 OpenAPI、API key 与只读模式，可接 Home Assistant/n8n/Shortcuts
- schema 驱动的 protobuf 编解码，无需 protoc 或 .proto 文件

## 适用场景

- 让 Claude/ChatGPT 帮我排一周晚餐并把食材加进购物清单
- 拍照小票一次性把买的东西录入储藏室并记录保质期
- 用 Home Assistant 或 n8n 脚本调用本地 HTTP API 管理食谱

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: |**MCP server**|93 tools for Claude, Cursor, VS Code and any other MCP client|
> L47: Samsung Food (formerly Whisk) has no public API, so ChatGPT and Claude cannot reach it on their own.

## 星数曲线

```mermaid
xychart-beta
    title "derdennis1012/unofficial-samsung-food-mcp 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ab02b625474f` · [字段定义](../../DATASET.md)*
