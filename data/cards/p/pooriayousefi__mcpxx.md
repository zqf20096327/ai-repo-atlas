# pooriayousefi/mcpxx

⭐ 4 · C++ · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/pooriayousefi/mcpxx) · 个人维护

**C++20 的 MCP 协议头文件库：构建工具服务器与客户端**

以 header-only C++20 实现模型上下文协议（版本 2026-07-28），提供 client 与 server API，支持 stdio 与 Streamable HTTP 双传输，JSON 与 HTTP 依赖以头文件形式内置于 include/。附 9 个独立工具服务器（shell、文件、目录、git、时间、随机数、统计、记忆、utility），各服务器默认 stdio 运行，可切换 HTTP 模式。无项目级构建系统，需逐个源文件用 C++20 编译器（Clang/GCC/MinGW）编译；shell 服务器需环境变量显式启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- header-only 的 MCP client/server API，双传输（stdio + Streamable HTTP /mcp）
- 附 9 个独立工具服务器，覆盖 shell、文件操作、git、统计等工具
- OpenAIBridge 可翻译 MCP 工具定义为 OpenAI 格式
- JSON（nlohmann）与 HTTP（cpp-httplib）依赖已内置 include/

## 适用场景

- 为本地 LLM 工具链搭建 MCP 工具服务器
- 在 C++ 项目中集成 MCP 客户端调用工具
- 以 HTTP 模式部署文件/git/shell 等工具服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: mcpxx is a C++20 implementation of the Model Context Protocol (MCP), with
> L6: header-only client and server APIs and nine standalone tool servers. It
> L17: - Connect to an MCP server over HTTP or launch a stdio server with `Client`.

## 星数曲线

```mermaid
xychart-beta
    title "pooriayousefi/mcpxx 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `dac7537022f6` · [字段定义](../../DATASET.md)*
