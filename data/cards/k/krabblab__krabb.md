# krabblab/krabb

⭐ 10 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/krabblab/krabb) · [官网](https://krabb.sh) · 个人维护

**可自托管的 agent 运行时/OS：插件化组合智能体并接入已有应用**

用 Rust 编写的轻量、可组合的开源 agent 运行时与 OS，可在单板机到服务器上自行托管。核心保持 provider 中立，通过隔离插件扩展能力：接入多家模型、Telegram/Discord 等聊天渠道、MCP 服务器与工具（文件系统/Git/shell/浏览器），并支持 ACP、A2A、AG-UI 实现外部 agent 互联。最小配置（守护进程+一个模型插件+一个渠道）约占用 50-70 MiB 内存。处于 1.0 之前的早期阶段，命令与配置可能发生不兼容变更；Linux/macOS/Windows 均提供一条命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- provider 中立核心+隔离插件架构，插件可选项全部可选
- 通过 ACP、A2A、AG-UI 连接外部 agent 与客户端界面
- MCP 能力：连接 MCP 服务器，并以 MCP client 形式暴露命名 agent
- 本地 Whisper 兼容可执行文件转写语音记录

## 适用场景

- 定时任务每天读取关注的新闻网站并在 Telegram 发送摘要
- 在树莓派等单板机上自托管个人 agent
- 通过 MCP 与已有 agent 生态互联

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Krabb: a self-hostable, open-source agent runtime and OS
> L21: Krabb keeps its core provider-neutral and adds capabilities through isolated
> L95: |Intelligence|Connects Krabb to the models it thinks with.|OpenAI, Anthropic, Gemini, OpenRouter, Codex, Ollama, Lo

## 星数曲线

```mermaid
xychart-beta
    title "krabblab/krabb 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e67fefedab89` · [字段定义](../../DATASET.md)*
