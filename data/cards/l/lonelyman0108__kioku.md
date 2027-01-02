# lonelyman0108/kioku

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/lonelyman0108/kioku) · 个人维护 · 中文 README

**为编程 agent 与个人助手提供自托管长期记忆与托管凭据服务**

以两个容器（Server + PostgreSQL）自托管的长期记忆与凭据管理服务：记忆条目用 Base30 短 ID 与 Markdown 双向链接组织，按 envs/realms/projects/runtimes 标签在会话启动时装配上下文；逐轮召回混合 pgvector 语义检索、PostgreSQL kioku_zh BM25 全文检索、场景亲和评分与 1 跳链接扩展。凭据与记忆解耦，以 AES-256-GCM 信封加密存储，并经 MCP 端点（/v1/mcp，最多 11 个工具）向 Claude Code、Codex 等 12 个客户端平台提供。无模型时核心功能可用；可选接入 embedding 与 chat 模型开启语义召回、自动摘要与整理建议。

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

- pgvector 语义检索 + BM25 全文 + 1 跳链接扩展的混合召回
- 凭据 AES-256-GCM 信封加密，kioku run 注入子进程并自动脱敏 stdout/stderr
- 整理建议（去重/合并/标记过期等 7 类）需人工审核后应用
- 三语（en/zh-CN/zh-TW）端到端支持，零外部字体/图标请求

## 适用场景

- 让 Claude Code/Codex 等编程 agent 跨终端、跨项目共享长期记忆
- 把数据库主机、端口、角色等上下文存入记忆而密钥不入上下文
- 完全离线的本地化部署（可指向本地 OpenAI 兼容模型端点）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Self-hosted long-term memory and managed credentials service for coding agents and personal assistants.
> L95: To inject managed credentials into a subprocess without exposing plaintext to an agent, run `kioku run -e VAR=<slug
> L117: `kioku` is the self-hosted server, PostgreSQL schema, HTTP/MCP API, and Web Console. `kioku-plugins` hosts the `@k

## 星数曲线

```mermaid
xychart-beta
    title "lonelyman0108/kioku 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-17", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 21
    line [15, 17, 18, 20, 20]
```

2026-12-13 15 → 2027-01-02 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e1e2fb488c4e` · [字段定义](../../DATASET.md)*
