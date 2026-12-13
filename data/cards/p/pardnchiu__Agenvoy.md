# pardnchiu/Agenvoy

⭐ 716 · Go · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**给个人用户的本机 24/7 AI agent 运行框架**

以单个 Go 二进制形式运行的本地 agent harness：以守护进程形式常驻用户机器，将请求拆解为步骤、调用工具并交付结果；无合适工具时自动编写脚本工具并在沙箱中测试后复用。内置 MCP server/client、多模型按任务路由、cron 调度、三层记忆、语音交互与密钥掩码，并可将共享工具库开放给 Claude Code、Codex 等 MCP 客户端。数据与凭证保存在本地 SQLite 与系统钥匙串；Windows 需经 WSL 运行，Android 经内置 Terminal 或 Termux+Ubuntu 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无合适工具时自动编写脚本工具、沙箱测试并注册复用
- 内置 MCP server/client，与 Claude Code、Codex 等共享沙箱工具库
- 多模型按任务路由，支持 Ollama/LM Studio 本地模型与 OpenAI 兼容端点
- 一句话创建 cron 调度任务，结果推送 Telegram/Discord

## 适用场景

- 在本机长期运行能调用工具与实时数据的个人 agent
- 让 Claude Code、Codex 等多个 agent 共用同一套自建工具
- 一句话创建定时任务并推送到聊天软件
- 通过 Telegram/Discord 在外网访问本机 agent 而不开端口

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Your private, local AI agent — running 24/7 on your own machine
> L6:  Say what you need in one sentence; it builds the tool, sandbox-tests it, and shares it with Claude Code, Codex and 
> L224: OpenClaw, Hermes Agent, DeepSeek Harness and pi are TypeScript or Python projects; Agenvoy's core is a single Go b

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 24 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 592 --> 727
    line [603, 604, 608, 615, 618, 621, 624, 628, 634, 642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688, 693, 700, 710, 716]
```

2026-11-14 603 → 2026-12-13 716（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4993fa967359` · [字段定义](../../DATASET.md)*
