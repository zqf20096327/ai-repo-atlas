# Codrihub/memora

⭐ 51 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Codrihub/memora) · [官网](https://memora.codrihub.tech) · 组织维护

**自托管的 AI agent 长期记忆库，经 MCP 读写 markdown 笔记**

面向自建服务器用户的 AI agent 记忆库：笔记为 git 版本化的纯 markdown 文件，agent 通过 MCP 的 89 个工具读写，单个 Rust 二进制同端口提供 HTTP API、MCP、Web UI 与 WebSocket，状态存于内嵌 SQLite。关键机制包括逐行审批（agent 改动需人工确认）、按 agent 的 key/scope/隐私规则、外部改动清单与备份恢复。内置 Mnemo 笔记 agent 需自备 OpenAI/Anthropic 或兼容 API key，无 web、shell 与永久删除权限。提供 npm、Docker、原生安装脚本与源码编译四种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供 89 个工具，按需加载工具以节省 token
- 逐行审批机制：agent 每次修改需用户确认具体改动
- 纯 markdown + git 历史笔记存储，支持 wikilinks、Kanban、graph 视图
- per-agent 密钥、scope 与隐私规则；44 类事件的签名 Webhooks

## 适用场景

- 给自托管的 AI agent 配一套可审计的长期记忆
- 用 Mnemo 定时整理、打标签、链接个人笔记
- 让 Claude/ChatGPT 等 MCP 客户端经 OAuth 读写自有知识库
- 团队内按 agent 分配读写权限与隐私范围

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L21: Memora is a self-hosted memory vault for AI agents. Notes are plain markdown
> L72: - **MCP for agents.** 89 tools for notes, folders, search, tags, graph traversal,

## 星数曲线

```mermaid
xychart-beta
    title "Codrihub/memora 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 54
    line [17, 18, 19, 36, 39, 40, 41, 43, 45, 49, 50, 51, 51]
```

2026-12-04 17 → 2027-01-02 51（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `174591fa028c` · [字段定义](../../DATASET.md)*
