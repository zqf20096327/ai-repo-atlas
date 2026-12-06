# mayank-urnextdoor/mcp-kit

⭐ 4 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/mayank-urnextdoor/mcp-kit) · 个人维护

**为 MCP 服务器提供鉴权、限流与审计的 TypeScript 框架**

一个构建 Model Context Protocol 服务器的 TypeScript 框架，补充官方 SDK 之外的运行层：作用域 bearer token 鉴权（仅存 SHA-256 哈希、常量时间比较）、按 token 的桶式限流、zod 校验的 defineTool 类型化工具定义、结构化日志与审计事件，支持 Streamable HTTP 与 stdio 两种传输。提供 token 管理 CLI 与 Notes CRUD 示例服务器。未发布到 npm，版本 0.1.0，通过 git clone 或复制 src/ 使用，需 Node.js 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 作用域 bearer token 鉴权与按 token 的桶式限流（可插拔存储）
- defineTool()：zod schema + 必需 scope + 类型化 handler
- Streamable HTTP（无状态）与 stdio 双传输运行同一套工具
- token 管理命令行工具（mint/list/revoke）与审计事件 hook

## 适用场景

- 把 MCP 服务器部署到网络环境并控制调用者权限与频率
- 为团队搭建带审计日志的 MCP 工具服务
- 作为新 MCP 服务器项目的起点模板或复制 src/ 到现有项目

## 场景标签

 · 领域:LLM 基础设施/MCP 服务器开发框架

## 证据(README 行号)

> L9: A small TypeScript framework for building Model Context Protocol servers that are safe to put on a network.
> L11: The official `@modelcontextprotocol/sdk` gives you the protocol and the transports. It leaves out everything around

## 星数曲线

```mermaid
xychart-beta
    title "mayank-urnextdoor/mcp-kit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-06 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `991c5355b432` · [字段定义](../../DATASET.md)*
