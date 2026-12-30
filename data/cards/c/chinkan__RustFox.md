# chinkan/RustFox

⭐ 18 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chinkan/RustFox) · 个人维护

**给个人用户的本地优先 Telegram AI 助手代理**

以 Rust 编写的开源自托管 Telegram AI 助手，默认通过 Ollama 在本机运行本地模型，也支持配置 OpenRouter、OpenCode、xAI 等 OpenAI 兼容云端作为可选回退链。接收消息后调用沙箱化工具（文件读写、命令执行、经 MCP 的网络搜索）循环完成任务，通过 SQLite 与向量 RAG 记忆上下文，支持技能/子代理、多机器人多人格、Cron 任务调度与内置 Web 门户。针对本地模型小上下文窗口做了工具路由裁剪、think 级别与委派/校验预算限制。以单二进制或源码构建分发，可注册为 systemd/launchd/Windows 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Provider LLM：Ollama 本地为主路径，云端回退链可配
- 工具路由（tool RAG）在 171 个工具场景下避免撑爆 49k 本地上下文
- SQLite + 向量混合检索（FTS5）持久记忆与 RAG
- 单进程多 Telegram 机器人，各自绑定人格、模型与工具白名单

## 适用场景

- 在 Telegram 里托管一个读写本地文件、能跑命令的 AI 助手
- 用本地模型跑日常任务避免 API key 与按 token 计费
- 定时执行 cron/一次性任务并把结果拉回对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: An open-source, self-hosted, **local-first** Telegram AI assistant written in Rust. It solves a simple problem: mos
> L17: Drop a file, ask a question, schedule a task — RustFox handles it. The default path is a **local model via Ollama**
> L33: |🤖 **AI Agent**|Multi-provider LLM (OpenRouter, local Ollama, any OpenAI-compatible endpoint), agentic loop with to

## 星数曲线

```mermaid
xychart-beta
    title "chinkan/RustFox 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-23", "2026-12-30"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-12-01 14 → 2026-12-30 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4875a855c7e2` · [字段定义](../../DATASET.md)*
