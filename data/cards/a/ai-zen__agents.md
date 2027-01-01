# ai-zen/agents

⭐ 14 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ai-zen/agents) · 组织维护 · 中文 README

**自托管的 Node.js LLM agent 工具包：运行 agent 会话与工具循环**

以本地 host 形式运行的 agent 工具包，将会话、工作区、消息、附件、模型目录、设置与凭据保存在数据根目录下并通过 WebSocket 提供服务。内核负责单个 agent 的请求与工具循环，组装层从磁盘构建 agents、工具与 MCP 服务器，会话宿主基于 SQLite。支持运行中的回合内排队发消息、后台命令、多 agent 会话协作、前缀缓存设计、按维度声明 allow/deny 权限、MCP 渐进披露与上下文交接，另提供 ACP 接入编辑器与 stdio 一次性问答模式。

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

- 回合运行中可排队注入消息，high/low 优先级分别在不同时机处理
- 上下文超阈值时生成交接文档，会话在干净上下文中继续并保留归档
- 权限按 tools/skills/MCPs 维度声明 allow/deny，未授权工具不进入模型能力列表
- MCP 渐进披露：通过 load_mcp/call_mcp_tool 按需加载，避免全部定义进入上下文

## 适用场景

- 在本机自托管运行 agent 会话并通过 WebSocket 供客户端读写
- 用 Router/Worker 方式组合多个 agent 定义做协作任务
- 让 agent 在后台运行构建/测试等长命令并继续对话
- 在支持 ACP 的编辑器中接入该 host

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: The local agent host of AI-Zen. It runs on your machine, keeps sessions, workspaces, messages, attachments, the mode
> L43: |`packages/core`|Kernel: the loop and events of a single agent|

## 星数曲线

```mermaid
xychart-beta
    title "ai-zen/agents 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-31 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7e11fac25b08` · [字段定义](../../DATASET.md)*
