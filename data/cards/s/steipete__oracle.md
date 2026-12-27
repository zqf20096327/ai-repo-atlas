# steipete/oracle

⭐ 4,086 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/steipete/oracle) · [官网](https://askoracle.sh) · 个人维护

**把提示词与本地文件打包发给大模型并将回答存档的 CLI/MCP 工具**

Oracle 是一个 CLI 与 MCP 服务器：将用户提示词与选定的文件（支持目录、glob 与排除规则）打包，经 API 或已登录浏览器发送给大模型，并把回答按会话保存在 ~/.oracle/sessions 下供后台完成与重放。提供 --render/--dry-run 本地预览与 token 估算、生成带稳定行号的文本包以便 path:line 引用、多模型面板记录各模型用量与成本。需 Node.js 24+；浏览器模式需 Chrome 与一次性登录；API 模式需配置对应密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 MCP 服务器双形态，--file 支持文件/目录/glob/排除组合上下文
- API 与浏览器双引擎：API 支持多服务商端点，浏览器模式复用已登录 ChatGPT/Gemini 会话
- 会话持久化于 ~/.oracle/sessions，支持 --followup 追问与多模型面板
- 生成带稳定行号的 bundle，回答可引用 path:line

## 适用场景

- 让模型审查本地代码包的发布风险或竞态问题
- CLI 与 Claude Code、Codex、Cursor 等 MCP 客户端集成
- 一次运行中对比多个模型的输出、用量与成本
- 无需密钥先本地渲染并检查发送给模型的上下文

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Oracle is a CLI and MCP server that bundles a prompt with the files you select, sends the bundle through an API or 
> L68: API mode supports OpenAI, Azure OpenAI, Anthropic, Gemini, xAI, OpenRouter, and compatible endpoints. The API defau
> L97: For agent integrations, run the `oracle-mcp` stdio server or install the Oracle skill from this repository. See MCP

## 星数曲线

```mermaid
xychart-beta
    title "steipete/oracle 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4075 --> 4087
    line [4077, 4076, 4077, 4080, 4081, 4084, 4083, 4085, 4086, 4085, 4084, 4083, 4084, 4083, 4084, 4082, 4080, 4079, 4085, 4086]
```

2026-11-28 4,077 → 2026-12-27 4,086（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b83bed536519` · [字段定义](../../DATASET.md)*
