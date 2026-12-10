# phughesmcr/deno-mcp-template

⭐ 34 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/phughesmcr/deno-mcp-template) · [官网](https://jsr.io/@phughesmcr/deno-mcp-template) · 个人维护

**用 Deno 构建与发布 MCP 服务器的模板仓库**

面向 TypeScript 开发者的 MCP 服务器起始模板：克隆后经 setup 任务改名即可开发，内置 STDIO 与无状态 HTTP 双传输、限流/CORS/bearer 认证等安全中间件、Deno KV 持久化、微VM 沙箱执行、示例 tools/resources/prompts、MCP Apps UI 与 GitHub Actions CI/CD。同一代码库可产出本地 STDIO 服务、HTTP 服务、JSR 包、跨平台原生二进制（win/mac/linux 五目标）、.mcpb 捆绑包及 Deno Deploy 托管应用。基于 @modelcontextprotocol/server 2.x 与协议 2026-07-28 版，通过 --legacy-stdio 兼容 2025 版客户端（如 Claude Desktop）。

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

- 一份代码产出 STDIO/HTTP 服务、JSR 包、原生二进制、.mcpb 捆绑与 Deno Deploy 五种分发形式
- 内置限流、CORS、bearer 认证、DNS rebinding 校验等 HTTP 安全中间件
- Deno KV 持久化与 @deno/sandbox 微VM 沙箱执行
- deno task strip 一键精简示例代码，保留最小骨架

## 适用场景

- 快速启动一个生产级 MCP 服务器开发项目
- 把 MCP 工具打包成 Claude Desktop 一键安装的 .mcpb
- 为自有领域逻辑接入 elicitation、sampling、KV 订阅等 MCP 特性
- 用 GitHub Actions 自动化 MCP 服务器的发布与部署

## 场景标签

 · 领域:LLM 基础设施/MCP 开发工具

## 证据(README 行号)

> L17: **The batteries-included starting point for building production MCP servers in TypeScript.**
> L19: Clone, run setup, start building. Ships with STDIO + HTTP transports, security middleware, persistent state, sandbo

## 星数曲线

```mermaid
xychart-beta
    title "phughesmcr/deno-mcp-template 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-11 34 → 2026-12-10 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `e15438177f47` · [字段定义](../../DATASET.md)*
