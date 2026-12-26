# ktamas77/openborg

⭐ 10 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ktamas77/openborg) · [官网](https://openborg.org) · 个人维护

**自托管平台：为 AI agent 分配隔离的 Linux 计算机并托管其运行**

开源、自托管的 agent 基础设施：每个 agent 获得独立的 Linux 容器，包含专属桌面、网络、终端、工作区与 Chromium 数据，浏览器会话跨重启持久且在 agent 间隔离。用户可在实时桌面旁观、随时接管键鼠并交还；支持按 agent 选择 Claude、GPT、Grok、Gemini、OpenRouter 或 OpenAI 兼容端点模型，任务默认最多 40 次模型调用、5 分钟时长。通过 Docker Compose 部署，提供 macOS/Linux/Windows 桌面客户端，内置 Vault 凭据管理、计费与支出限额、定时任务、Slack 与 MCP 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立 Linux 容器与隔离的 Chromium 会话/配置文件
- 实时桌面旁观与键鼠接管、远程终端
- 按 agent 选择多提供商模型及 OpenAI 兼容端点
- 计费统计、支出限额与定时/webhook 自动化

## 适用场景

- 让 agent 在隔离环境中完成网页研究与报告保存
- 同一站点用不同账号并行运行多个 agent
- 定时执行自动化任务并将结果推送到 Slack
- 通过 MCP 客户端或自定义 MCP 工具接入 agent

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Your agents. Their computers. Your infrastructure.
> L32: - **Host it yourself.** Run on your laptop or a Linux server with Docker Compose. Your agent computers, browser sta
> L30: - **Choose the model per agent.** Use Claude, eligible GPT and Codex models, Grok, Gemini, models from OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "ktamas77/openborg 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 11
    line [4, 7, 9, 10, 10]
```

2026-12-02 4 → 2026-12-26 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3c18c1d29caf` · [字段定义](../../DATASET.md)*
