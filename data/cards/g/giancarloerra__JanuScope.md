# giancarloerra/JanuScope

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/giancarloerra/JanuScope) · [官网](https://januscope.com) · 个人维护

**本地 MCP 策略代理：为任意 MCP 服务器加护栏与审计**

JanuScope 是运行在 MCP 客户端与 MCP 服务器之间的本地策略代理，不经过托管网关。一份 YAML 配置（Lens）即可包装任意 MCP 服务器：屏蔽危险工具、在返回值进入模型前脱敏 PII、记录调用结果（JSONL 审计）、限制 SQL 写操作、注入数据库 schema 以减少发现调用。内置 20 个 Lens 覆盖主流数据库、SaaS API、GitHub 与文件系统，提供基准数据（Postgres 测试中 84% 更少 token）。仅依赖 Node.js 20+，通过 npx 首次使用时自动获取。许可证为 AGPL-3.0，另对 AGPL 受阻的组织提供商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 YAML Lens 包装任意 MCP 服务器，内置 20 个 Lens
- 工具屏蔽、PII 脱敏、SQL 变更门控与 JSONL 审计日志
- 数据库 schema 预注入以减少发现调用，基准显示 84% 更少 token
- 支持 Claude Code、VSCode Copilot、Codex、Cursor 等任意 MCP 客户端

## 适用场景

- 让 AI 助手安全访问生产数据库而不暴露写权限
- 在 LLM 读取结果前自动脱敏 PII 字段
- 审计 AI 对 MCP 工具的全部调用记录
- 通过 schema 注入减少 token 消耗与响应延迟

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: **JanuScope is the local MCP policy proxy. One YAML wraps any MCP server with policy, redaction, audit, and databas
> L18: One YAML (called a **Lens**) wraps any MCP server with **security guardrails, schema injection**, and **full audit 

## 星数曲线

```mermaid
xychart-beta
    title "giancarloerra/JanuScope 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-09"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-10 32 → 2026-12-09 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `75d2a4a241bc` · [字段定义](../../DATASET.md)*
