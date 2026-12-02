# lvndry/jazz

⭐ 56 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/lvndry/jazz) · [官网](https://lvndry.github.io/jazz/) · 个人维护

**Agent 运行框架：把模型配置成可无人值守运行的助手**

Jazz 是一个 agent harness：通过单个 JSON 文件定义主模型与伴生模型、persona、工具与权限，将模型驱动为可无人值守运行的 agent。开箱支持文件、git 与网页操作，可接入收件箱、Obsidian 库或搜索提供商。同一 agent 可在终端 REPL、脚本一次性命令、定时工作流、GitHub Action 以及 Telegram/Discord/iMessage/WhatsApp 等自有渠道运行，需要授权时通过聊天或通知目标征询用户。支持 25 个提供商，其余通过 MCP 接入；按模型能力组合分工，并报告已知的调用费用估算。安装为单个自包含二进制，无需 Node/npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 JSON 文件定义主模型、伴生模型、persona、工具与权限
- 25 个提供商，含 ollama/llama.cpp/vllm/sglang 自托管模型，其余经 MCP 接入
- 多 surface 运行：终端、脚本、定时工作流、GitHub Action、Telegram/Discord 等机器人
- 按模型能力组合分工：推理、图像/音频/视频理解或生成分别绑定不同模型

## 适用场景

- 在终端或脚本中运行处理文件、git、网页任务的 agent
- 通过自有服务器上的 Telegram/Discord 机器人日常对话使用 agent
- 用定时工作流执行每日例行任务（如晨间天气提醒）
- 用 GitHub Action 自动审查 PR

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Jazz is an agent harness: the loop, guardrails, and surfaces that turn a model into an
> L11: permissions in one JSON file, and Jazz runs it in your terminal, from scripts, on a
> L23: 25 providers are supported, including OpenAI (with an API key or a ChatGPT Plus/Pro plan), Anthropic (with an API k

## 星数曲线

```mermaid
xychart-beta
    title "lvndry/jazz 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-28", "2026-12-02"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-10-30 54 → 2026-12-02 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `e69a7d587eff` · [字段定义](../../DATASET.md)*
