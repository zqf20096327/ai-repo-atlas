# steipete/oracle

⭐ 4,085 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/steipete/oracle) · [官网](https://askoracle.sh) · 个人维护

**开发者 CLI/MCP：把上下文打包发给多模型获取第二意见**

Oracle 是一个 CLI 与 MCP 服务器：将提示词与用户选定的文件打包，通过 API 或登录的浏览器会话发送给 AI 模型，并把结果存为可回放、可跟进的会话。面向需要第二模型审查的开发者与编码 agent。机制上支持 --render 本地预览 bundle、--file globs 组合上下文、API/browser/render 三种引擎、--models 多模型面板并记录用量与费用，提供 oracle-mcp stdio 服务器供 Claude Code/Codex/Cursor 等客户端集成。需 Node.js 24+。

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

- --file 支持 globs 与排除项，本地 --render/--dry-run 预览 bundle 与 token 估算
- API 模式支持 OpenAI/Azure/Anthropic/Gemini/xAI/OpenRouter 及兼容端点；browser 模式用 Chrome 自动化访问登录会话
- 会话存储于 ~/.oracle/sessions，支持后台完成、重放与 --followup
- 提供 oracle-mcp stdio 服务器与多模型面板（per-model 用量/费用记录）

## 适用场景

- 让第二个模型基于实际项目文件审查我的代码/发布风险
- 在编码 agent 里通过 MCP 调用 oracle 做二次审查
- 同一 prompt 跑多个模型并对比输出与费用

## 场景标签

`代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Oracle is a CLI and MCP server that bundles a prompt with the files you select, sends that context to an AI model t
> L97: For agent integrations, run the `oracle-mcp` stdio server or install the Oracle skill from this repository. See MCP

## 星数曲线

```mermaid
xychart-beta
    title "steipete/oracle 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 4063 --> 4087
    line [4065, 4066, 4067, 4068, 4069, 4070, 4073, 4074, 4075, 4074, 4072, 4076, 4077, 4076, 4077, 4080, 4081, 4084, 4083, 4085, 4085]
```

2026-11-11 4,065 → 2026-12-10 4,085（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6b71d62b2654` · [字段定义](../../DATASET.md)*
