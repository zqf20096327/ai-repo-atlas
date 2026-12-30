# steipete/oracle

⭐ 4,092 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/steipete/oracle) · [官网](https://askoracle.sh) · 个人维护

**把提示与文件打包发给 LLM 的 CLI 与 MCP 服务器**

Oracle 是一个 CLI 与 MCP 服务器：将提示词与用户选定的文件打包，通过 API 或已登录的浏览器会话发送给模型，并把回答存入本地会话。支持三种引擎：API（配置 provider 密钥）、Browser（Chrome 自动化 ChatGPT/Gemini 登录态）、Render（仅渲染 bundle 供自查）。文件选择支持 glob 与 .gitignore 规则，输出 bundle 带稳定行号便于 path:line 引用；会话可后台运行、重放与续问，--models 可多模型并列运行并记录用量与成本。需要 Node.js 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种引擎：API、浏览器登录态、纯本地渲染 bundle
- --models 多模型并列运行并记录每模型用量与成本
- 文件选择支持 glob、排除项与 .gitignore，bundle 带行号引用
- 提供 oracle-mcp stdio 服务器，可接入 Claude Code、Codex、Cursor 等 MCP 客户端

## 适用场景

- 把代码文件打包发给模型做审查或审计
- 用已登录的 ChatGPT/Gemini 浏览器会话免密钥提问
- 同一提示并列运行多个模型比较输出与成本
- 把 oracle 作为 MCP 工具集成到 coding agent 工作流

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Oracle is a CLI and MCP server that bundles a prompt with the files you select, sends the bundle through an API or 
> L58: For a single model that supports both engines, a fresh install uses the API when `OPENAI_API_KEY` or `OPENROUTER_AP
> L99: For agent integrations, run the `oracle-mcp` stdio server or install the Oracle skill from this repository. See MCP

## 星数曲线

```mermaid
xychart-beta
    title "steipete/oracle 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4076 --> 4093
    line [4077, 4080, 4081, 4084, 4083, 4085, 4086, 4085, 4084, 4083, 4084, 4083, 4084, 4082, 4080, 4079, 4085, 4086, 4087, 4092]
```

2026-12-01 4,077 → 2026-12-30 4,092（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `36b59d744f78` · [字段定义](../../DATASET.md)*
