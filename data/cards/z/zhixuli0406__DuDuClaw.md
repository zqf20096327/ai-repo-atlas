# zhixuli0406/DuDuClaw

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/zhixuli0406/DuDuClaw) · [官网](https://duduclaw.dudustudio.monster/) · 组织维护 · 中文 README

**把 AI 编码 CLI 接入 11 个聊天渠道的托管网关**

DuDuClaw 是一个 Rust 单二进制网关，将 Claude Code、Codex 等 AI 命令行工具接入 Telegram、LINE、Discord 等 11 个消息平台，附独立评审器审查产出、成本日志与本地记忆（SQLite 时序记忆 + HippoRAG-lite 检索）。核心机制：MCP（JSON-RPC 2.0）桥接 AI 运行时，253 个 MCP 工具跨后端共享，多账号轮换与跨提供商 failover。不自带 LLM，需先装受支持的 CLI 或提供 OpenAI 兼容 API key。提供 Tauri 桌面应用、npm 安装、Yocto 整机镜像（pre-GA）与源码构建四种安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 11 个消息渠道接入，per-agent bot token，热启动/停止
- 253 个 MCP 工具（stdio 与 HTTP/SSE 传输），跨 Claude/Codex/Grok/OpenAI 兼容运行时共享
- SQLite 时序记忆 + HippoRAG-lite 知识图谱检索 + 艾宾浩斯遗忘曲线归档
- 本地推理支持 llama-server/Ollama/vLLM/llamafile 等 OpenAI 兼容服务器

## 适用场景

- 让团队通过 Telegram/LINE/Discord 与 AI agent 协作交付任务
- 在多个 LLM CLI 后端间切换并保留会话上下文
- 自托管部署，配置与记忆数据留在本机
- 通过 OpenAI 兼容服务器接入本地模型，无需云账号

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L7: DuDuClaw turns AI command-line tools such as Claude Code and Codex into AI employees who actually deliver: they staf
> L47: The AI runtime is the brain, DuDuClaw is the plumbing, and MCP (JSON-RPC 2.0) is the bridge. Swap the brain, keep t
> L50: AI Runtime (brain) — Claude Code / Codex / Grok / … (10 CLIs) / OpenAI-compat

## 星数曲线

```mermaid
xychart-beta
    title "zhixuli0406/DuDuClaw 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-02", "2026-12-06"]
    y-axis "stars" 49 --> 54
    line [50, 51, 52, 53]
```

2026-11-06 50 → 2026-12-06 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d5eece111cbb` · [字段定义](../../DATASET.md)*
