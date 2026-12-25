# oyasmi/pipiclaw

⭐ 20 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/oyasmi/pipiclaw) · [官网](https://www.npmjs.com/package/@oyasmi/pipiclaw) · 个人维护 · 中文 README

**常驻钉钉的个人 AI 研发助手运行时，统筹模型与 Coding Agent**

运行在开发者本机或服务器上的自托管 AI 助手运行时：以钉钉 Stream 模式私聊/群聊与 OpenAI Responses 兼容 Web API（Unix Socket + 可选 HTTP）为主渠道，附带终端控制台 pipiclaw tui。核心机制包括后台长程任务通道（standard/optimize/compete/evolve 四种模式）、委派本机 Claude Code/Codex/Cursor/Antigravity 子智能体、Git worktree 隔离与读写租约、分层记忆（长期记忆 + 工作日记 + SQLite FTS5 检索）、预算熔断与不经过大模型的硬控制命令。需 Node.js >= 22.19.0，支持 Linux/macOS，Windows 走 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 钉钉 AI Card 流式交互 + OpenAI Responses 兼容 Web API 双渠道，无需公网 IP
- 统一调度本机 Claude Code / Codex / Cursor / Antigravity 子智能体
- 后台长程任务四种模式与预算/异常熔断，跨小时推进可恢复
- 分层记忆：长期记忆、按天工作日记、SQLite FTS5 全文检索与观察期遗忘

## 适用场景

- 在手机钉钉上随时给开发机上的助手交办任务并跟进进度
- 把 Claude Code/Codex 等订阅工具纳入统一调度，按任务档位分配模型
- 设置 Cron 定时巡检仓库提交与报错日志，异常时自动推送报告
- 通过官方 OpenAI SDK 从 CI 或脚本接入同一个带记忆的助手

## 场景标签

`AI 助手` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **住进钉钉、开放 Responses API 的全天候个人 AI 研发助手**
> L25: **Pipiclaw 把这些碎片串成一个真正属于你的个人助手**：它常驻在你的开发机或服务器上，以**钉钉**（免公网 IP 随时随地交互）与 **OpenAI Responses 兼容 Web API**（本地 Unix Soc
> L135: ### 第 3 步：接入 Claude Code / Codex / Cursor / Antigravity（可选）

## 星数曲线

```mermaid
xychart-beta
    title "oyasmi/pipiclaw 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e7865182d08e` · [字段定义](../../DATASET.md)*
