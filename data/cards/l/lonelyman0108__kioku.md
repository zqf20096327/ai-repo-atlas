# lonelyman0108/kioku

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/lonelyman0108/kioku) · 个人维护 · 中文 README

**为编码 Agent 与个人助手提供自托管长期记忆与凭据管理服务**

Kioku 是一个自托管服务（Server + PostgreSQL 双容器），为编码 Agent 和个人助手提供跨终端、跨项目共享的扁平记忆库与托管凭据。核心机制包括：Base30 短 ID 与 Markdown 双向链接、按 env/realm/project/runtime 标签的会话启动装配、pgvector 语义检索与 PostgreSQL 中文 BM25 全文检索混合的逐轮召回、AES-256-GCM 加密的凭据单独存储与子进程注入、以及先审核后应用的记忆整理建议。无模型时仍可用全文检索与凭据管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 端点 /v1/mcp 暴露最多 11 个记忆与凭据工具，覆盖 12 个编码 Agent 平台
- pgvector 语义检索 + kioku_zh BM25 中文全文检索的混合召回，无嵌入模型时回退纯全文
- 凭据 AES-256-GCM 加密存储，kioku run 注入子进程并自动脱敏 stdout/stderr
- 多 provider 模型目录（embedding/organize/fast 三个路由槽）驱动后台摘要与整理

## 适用场景

- 让 Claude Code、Codex 等编码 Agent 跨项目共享长期记忆
- 托管数据库密码等凭据，避免密钥进入 Agent 上下文
- 完全离线的内网环境部署 Agent 记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Self-hosted long-term memory and managed credentials service for coding agents and personal assistants.
> L27: - **4D Presence Engine.** Tag memories directly with `envs`, `realms`, `projects`, and `runtimes`. On session start
> L69: To inject managed credentials into a subprocess without exposing plaintext to an agent, run `kioku run -e VAR=<slug

## 星数曲线

```mermaid
xychart-beta
    title "lonelyman0108/kioku 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-21"]
    y-axis "stars" 14 --> 19
    line [15, 17, 18, 18]
```

2026-12-13 15 → 2026-12-21 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `faff54d4bc2b` · [字段定义](../../DATASET.md)*
