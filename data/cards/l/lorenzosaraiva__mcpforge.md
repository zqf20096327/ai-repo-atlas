# lorenzosaraiva/mcpforge

⭐ 18 · TypeScript · 推送 2026-12-20 · [GitHub](https://github.com/lorenzosaraiva/mcpforge) · 个人维护

**从 OpenAPI 或文档页生成 MCP 服务器的 Node.js CLI 工具**

读取 OpenAPI 3.0/3.1/Swagger 2.0 规范或抓取文档页，生成带鉴权脚手架的 TypeScript MCP 服务器；通过 Claude 进行端点精选（默认严格模式不超过 25 个工具）并规划面向任务的工作流工具；提供生成后验证（stdio 握手、工具注册、本地 mock 请求兼容性）、上游规范漂移检测与风险分级、注册表搜索/安装/发布流程；可托管写入 Cursor、Claude Desktop、VS Code 的客户端配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 OpenAPI 规范或 docs 页面生成完整 TypeScript MCP 服务器
- AI 端点精选（--optimize）压缩工具数量并重写描述
- 生成请求兼容性验证与上游 spec 漂移检测（diff/update）
- 社区注册表：search/add/publish 管理 MCP 服务器

## 适用场景

- 把已有 REST API 快速暴露为 MCP 工具供 IDE 中的模型调用
- 没有 OpenAPI 规范时从文档页推断 API 并生成服务器
- 维护生成的 MCP 服务器与上游 API 变更同步
- 发布经过验证的 MCP 服务器到注册表供他人安装

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Generate MCP servers from OpenAPI specs or docs pages, then verify generated request compatibility before you publis
> L96: - Generates a complete TypeScript MCP server with auth scaffolding and docs
> L105: - **AI endpoint curation** (`--optimize`) - Uses Claude to cap noisy APIs to a smaller, better-described public su

## 星数曲线

```mermaid
xychart-beta
    title "lorenzosaraiva/mcpforge 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-27 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0a183a97576e` · [字段定义](../../DATASET.md)*
