# cubinet-code/paperless-ngx-mcp

⭐ 18 · TypeScript · ISC · 推送 2026-12-27 · [GitHub](https://github.com/cubinet-code/paperless-ngx-mcp) · [官网](https://www.npmjs.com/package/paperless-ngx-mcp) · 个人维护

**把 Paperless-ngx 文档管理暴露给 AI 助手的 MCP 服务器**

实现 Model Context Protocol 的服务器，通过 Paperless-NGX REST API 让 AI 助手操作文档、标签、通信人、文档类型、自定义字段、保存视图、存储路径、工作流、分享链接、笔记、回收站和任务。覆盖 Paperless-ngx 3.6（旧版本有对应的历史版本包）。安全机制包括：外发或批量破坏性操作默认弹出人工审批提示、delete 类工具要求 confirm: true、可选访问配置档（full/organize/read）限制可用工具、CI 逐端点核对上游 API schema。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Paperless-NGX REST API 暴露文档、标签、工作流、邮件规则等全量端点
- 外发与批量破坏性操作默认需人工审批（MCP elicitation 提示）
- CI 测试将 /api/schema/ 每个端点与工具清单核对，防止上游新增端点遗漏
- 提供 npx、Docker 镜像、Claude Desktop 一键扩展与 MCP Registry 多种安装方式

## 适用场景

- 用对话方式检索、整理、标注 Paperless-ngx 中的文档
- 让 AI 助手批量合并通信人或整理收件箱（先提方案、经确认后执行）
- 通过自然语言创建去除 PDF 密码的工作流或邮件规则

## 场景标签

`AI 助手` `知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A Model Context Protocol server for Paperless-NGX. Exposes the full Paperless-NGX REST API to AI assistants — docume
> L18: - **Install it your way:** `npx`, a Docker image, a one-click Claude Desktop extension, or the official MCP Registr
> L31: claude mcp add paperless --scope user \

## 星数曲线

```mermaid
xychart-beta
    title "cubinet-code/paperless-ngx-mcp 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-27", "2026-12-30"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-01 16 → 2026-12-30 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bd07575efe62` · [字段定义](../../DATASET.md)*
