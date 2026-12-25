# Adnanali5454/aios

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Adnanali5454/aios) · [官网](https://syedaliadnan.com) · 个人维护

**自托管个人 AI 操作系统：本地优先路由、文件式代理、调度与语音采集**

跑在自有 Mac 上的个人 AI 操作系统，含四个组件：LLM 路由器按任务画像将调用分配给本地 Ollama 或 Claude 并记录成本；代理以 Obsidian vault 中的 Markdown 文件夹加 config.json 定义，带工具白名单与记忆文件；分钟级调度器附带按序修复 Docker/Postgres/服务器/隧道的 watchdog；ear 组件经加密通道采集音频并在本地转录、识别说话人、提取承诺事项，提供 19 个 MCP 工具。要求 macOS 14+ Apple Silicon、Node 22+、Python 3.11+ 与 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一代入面 callLLM()：按任务画像路由本地/云模型、失败回退、逐调用计费与日志
- 代理为纯 Markdown 文件夹，可在 Obsidian 中直接编辑并版本化
- watchdog 按依赖顺序自修复服务链，故障经 Telegram 通知
- ear 语音管线：设备端 VAD、AES-GCM 加密、本地转录与说话人识别

## 适用场景

- 在一台常开 Mac 上自托管个人 AI 助手，数据不出内网
- 把日常对话转录成待办与承诺清单并每日复盘
- 让文件式代理执行定时任务并通过 CLI 手动触发
- 通过 MCP 让 Claude、Cursor 等客户端检索个人日程与笔记

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13:  AIOS is a personal AI operating system: a local-first LLM router, file-based agents you edit in Obsidian, an
> L40: A request names a task profile, not a model. The router picks local Ollama or Claude, falls back on error, prices t
> L74: |`router/`|TypeScript|One `callLLM()` for every model. Routes by task profile to local Ollama or Claude, falls back

## 星数曲线

```mermaid
xychart-beta
    title "Adnanali5454/aios 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9caa27e3e4c0` · [字段定义](../../DATASET.md)*
