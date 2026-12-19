# fivationhq/agentcote

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/fivationhq/agentcote) · [官网](https://agentcote.com/?ref=github) · 组织维护

**自托管看板：统一监控并操控多台机器上的编码 agent**

以 Go 编写、基于 PocketBase 的自托管 hub：各机器上的 Claude Code、Codex、Antigravity 会话通过各自 hooks 或 skill 上报状态（Working/Idle/Needs you/Stale），汇聚到同一看板，按 workspace 分组。支持从手机 PWA 回答会话问题或排队下一条指令，控制功能默认关闭、逐机开启，可用 Ed25519 签名验证指令。hub 不保存厂商登录凭据；上报调用 2 秒超时且静默失败。提供 Docker Compose 演示与沙箱部署，也可本地二进制或 Fly.io 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 harness（Claude Code/Codex/Antigravity）会话统一上报同一看板
- 支持 Ollama、vLLM、LM Studio、llama.cpp 等本地模型端点
- opt-in 远程控制与 Ed25519 签名的操控消息
- 手机 PWA 与 QR 码配对登录、Slack/Discord/ntfy 告警

## 适用场景

- 同时跑多个项目的编码 agent，一块看板看哪些会话在等我
- 离开工位时用手机回复 agent 的提问或排队指令
- 在笔记本、台式机、GPU 服务器之间跟进同一项目进度
- 把客户项目与个人工作按 workspace 分开管理

## 场景标签

 · 领域:开发者工具/agent 编排监控

## 证据(README 行号)

> L11: **One self-hosted dashboard for all your coding agents at once.**
> L58: |**Claude Code** (local CLI / desktop / **local models**)|✅ Full support|Automatic lifecycle hooks + opt-in Stop-ho
> L82: AgentCote solves this with the least machinery that works: hooks you already have in each harness, one CLI, and one

## 星数曲线

```mermaid
xychart-beta
    title "fivationhq/agentcote 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2cdac3763b5c` · [字段定义](../../DATASET.md)*
