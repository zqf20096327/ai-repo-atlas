# algoprog/hydor

⭐ 20 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/algoprog/hydor) · [官网](https://hydor.app) · 个人维护

**统一托管多种 AI 编码代理的桌面应用，提供共享记忆与调度**

面向终端用户与开发者的 agent 托管应用：在同一界面运行 Claude Code、Codex、Gemini CLI 等代理程序，或直接接入云端/本地模型；跨代理共享统一记忆库，支持多账号在用量上限间自动切换会话。代理以图表、文档、幻灯片等可编辑产物回答，应用自带目标完成度检查、定时任务、子代理分工与手机端审批。提供 Mac/Windows/Linux 安装包、Docker 镜像与 Linux 用户级服务部署，许可证为 AGPL-3.0，声明无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨代理统一记忆：一个代理获知的信息所有代理可用
- 多账号用量轮转：会话在配额用尽时自动迁移并保留历史
- 支持本地模型（Ollama/vLLM/llama.cpp）与云端付费计划复用
- 目标检查、定时任务、子代理分工与手机端通知审批

## 适用场景

- 在已订阅的 Claude/ChatGPT 计划内运行编码代理而不额外付费
- 让多个代理共享项目记忆与上下文
- 设定目标后由代理多轮迭代直到检查通过
- 通过 Telegram/Discord/Slack 远程下达任务并审批

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The everything app for AI agents
> L10:  Works with: Claude Code · Codex · Gemini CLI · Antigravity CLI · Kimi CLI · Grok Build · OpenRouter · Ollama · vLL
> L35:  Hydor's own agent takes any model: one in the cloud, or a local model that runs on your own computer with Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "algoprog/hydor 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 21
    line [3, 10, 14, 15, 17, 18, 20, 20]
```

2026-12-09 3 → 2026-12-25 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9ca1070c1446` · [字段定义](../../DATASET.md)*
