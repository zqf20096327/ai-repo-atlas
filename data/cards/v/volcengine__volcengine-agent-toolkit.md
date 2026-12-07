# volcengine/volcengine-agent-toolkit

⭐ 46 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/volcengine/volcengine-agent-toolkit) · 组织维护 · 中文 README

**给 AI coding agent 用的火山引擎云资源管理技能市场**

火山引擎团队维护的 skill marketplace，面向 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等 AI coding agent。默认安装 volcengine-core 核心插件（账单管理、ve CLI、故障诊断、文档检索、find-skills、反馈），其余按产品域拆为可选插件（方舟、存储、数据库、容器、安全、网络等），由 volcengine-find-skills 统一发现并按需安装单个 skill。内置远程 MCP 服务，支持 tiny/read/confirm/full 四种调用模式；Agent 调用 ve 时须注入调用方标识环境变量，依赖 ve CLI ≥ 1.1.11。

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

- 核心插件默认安装，产品域 skill 由 finder 按 catalog 按需精确安装
- 内置远程 MCP（Streamable HTTP + OAuth），提供 API 检索/调用、沙箱脚本与文档检索工具
- tiny/read/confirm/full 四种模式控制 API 调用策略，confirm 模式下危险操作需用户确认
- 安装脚本支持 GitHub 与火山引擎 CDN 双通道，校验 SHA-256

## 适用场景

- 在 Claude Code/Codex 等对话中直接查询账单、诊断云资源故障
- 让 Agent 检索火山引擎官方文档并调用 OpenAPI
- 按需为 Agent 安装对象存储、日志服务、方舟等产品域技能
- 通过 veFaaS/Terraform skill 部署本地项目到火山引擎

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 火山引擎团队维护的 skill marketplace，面向 Claude Code / Codex / OpenCode / Cursor / Gemini CLI
> L25: |`volcengine-core`|核心|`volcengine-billing-and-cost-management`、`volcengine-cli`、`volcengine-troubleshooting`、`volce

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/volcengine-agent-toolkit 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 21 --> 48
    line [23, 27, 28, 30, 31, 34, 36, 37, 38, 39, 40, 41, 42, 44, 45, 46]
```

2026-11-07 23 → 2026-12-07 46（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `df484fb6522f` · [字段定义](../../DATASET.md)*
