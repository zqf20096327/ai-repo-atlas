# DanielHou315/overleaf-mcp-rt

⭐ 22 · TypeScript · AGPL-3.0 · 推送 2026-11-17 · [GitHub](https://github.com/DanielHou315/overleaf-mcp-rt) · [官网](https://www.npmjs.com/package/overleaf-mcp-rt) · 个人维护

**给 AI coding agent 提供 Overleaf LaTeX 项目实时读写与编译能力的 MCP 服务器**

一个实时 Model Context Protocol 服务器与 agent 插件，面向自托管 Overleaf Community Edition / Server Pro 及 overleaf.com，让 AI agent 通过 Overleaf 原生 OT 协议实时读取、编辑、评论和编译 LaTeX 项目，无需 git-bridge。提供 29 个工具覆盖项目发现、文档编辑、评论、文件管理与编译；附带 4 个 agent 技能（安装配置、编辑、LaTeX 工作流、评论）与两个 slash 命令。需 Node.js ≥ 20，以 npm 包形式发布，支持同时登录多个 Overleaf 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Overleaf 原生 OT 协议实时编辑，编辑在浏览器中以协作者形式呈现（约 100ms）
- 提供 29 个工具：项目发现、文档读写、评论、文件管理、编译与 PDF 下载
- 支持 trackChanges 将编辑以修订建议形式提交
- 一次登录多个 Overleaf 实例，工具以 host 参数切换

## 适用场景

- 让 Claude Code / Codex / Cursor 等 agent 直接修我 Overleaf 上的论文并修复编译错误
- 在自托管 Community Edition 上无需 git-bridge 即可接入 AI agent
- 让 agent 以修订建议（track changes）形式替我改 LaTeX，由我确认接受
- 维护多个 Overleaf 实例时统一用一台机器上的 agent 管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: > **A real-time Model Context Protocol server for Overleaf — self-hosted Community Edition / Server Pro *and* overle
> L10: Overleaf MCP lets AI coding agents read, edit, comment on and compile LaTeX projects on your own Overleaf server or
> L16: It is published on npm as `overleaf-mcp-rt` (`rt` for real-time) and works with any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "DanielHou315/overleaf-mcp-rt 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-10", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 21, 22, 22]
```

2026-11-26 17 → 2026-12-25 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `edff59f0ae1e` · [字段定义](../../DATASET.md)*
