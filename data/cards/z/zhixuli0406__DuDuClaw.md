# zhixuli0406/DuDuClaw

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/zhixuli0406/DuDuClaw) · [官网](https://duduclaw.dudustudio.monster/) · 个人维护 · 中文 README

**把 AI 编码 CLI 接入 11 个聊天渠道的自托管 Agent 网关**

以单个 Rust 二进制运行的自托管网关：将 Claude Code、Codex 等 CLI 后端作为『AI 员工』接入 Telegram、LINE、Discord、Slack、飞书等 11 个消息渠道，内置多账号轮换与跨提供商故障转移、SQLite 时序记忆与知识图谱检索、253 个 MCP 工具、Web 仪表盘。结果由独立评审环节复核，成本逐条记录，配置与记忆留在本地。需自备 AI 后端（CLI、API key 或本地 OpenAI 兼容服务），本体不含 LLM。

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

- 单 Rust 二进制内置渠道路由、记忆、安全策略与 Web 仪表盘
- 11 个运行时后端可切换，上下文在后端切换后保留
- 253 个 MCP 工具通过 stdio 与 HTTP/SSE 传输，可作独立 MCP 记忆服务器
- SQLite 时序记忆 + HippoRAG-lite 图检索 + 遗忘曲线归档

## 适用场景

- 让团队在 Telegram/Discord/飞书里直接使用编码 Agent
- 多个 Agent 分担不同岗位任务并支持定时派发
- 本地运行模型时无需云账号即可驱动 Agent
- 用任务板把工作交接给 AI 并跟踪进度

## 场景标签

`编码 Agent` `聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: All you need is one Rust binary. Channel routing, conversation memory, multi-account rotation, behavioral guardrails
> L47: The AI runtime is the brain, DuDuClaw is the plumbing, and MCP (JSON-RPC 2.0) is the bridge. Swap the brain, keep t
> L152: |Channels|11 channels (Telegram / LINE / Discord / Slack / WhatsApp / Feishu / Google Chat / Teams / WeCom / DingT

## 星数曲线

```mermaid
xychart-beta
    title "zhixuli0406/DuDuClaw 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 49 --> 54
    line [50, 51, 52, 53, 53]
```

2026-11-07 50 → 2026-12-07 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e0d0e86e2c75` · [字段定义](../../DATASET.md)*
